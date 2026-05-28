# 六、ADO.NET 实体数据模型

`实体关系图(ERD)` 在数据层建模中非常流行。它们允许架构师和开发人员创建一个与任何特定数据库的实际存储模式完全分离的概念模型。然而，对于数据驱动的应用来说，将概念模型映射到物理数据库是一个挑战，因为数据是从包含关系存储和基于对象的存储的各种源中存储和检索的。

这个挑战催生了大量的 `对象关系映射(ORM)` 工具，将代码中的`实体`和`关系`映射到特定于数据库的存储模式中。ADO.NET 也勇敢地面对挑战，提供了一个名为`实体数据模型(EDM)`的特性，这是一种与提供者无关的定义实体和关系的方式。EDM 允许开发人员用代码对数据建模，并使用 CLR 语言对实体类执行操作。Entity Framework 等工具在幕后使用 EDM 规范将实体类上的操作映射到物理数据库上的 CRUD 操作。尽管 EDM 被实体框架广泛使用，但规范并不局限于实体框架，还可以用来构建自己的 ORM 工具。EDM 规范也被 `WCF 数据服务`中的开放数据(OData) 协议服务使用。

在本章中，我们将讨论以下主题：

*   `实体数据模型`的体系结构。
*   EDM 如何使用概念、存储和映射模式工作。
*   ADO.NET 元数据的作用。
*   如何使用实体 SQL 查询概念模型。

在开始使用实体框架构建数据驱动的应用之前，EDM 是一个需要学习的重要概念。

## EDM 架构

EDM 允许您定义实体和关系。您可以使用 EDM 以存储提供者中立的方式对应用中的数据进行建模，然后根据该模型进行编程。

EDM 由三个相关的概念组成：

1.  `EDM 模式`：一组表示设计模式的 XML 文件。
2.  `ADO.NET 元数据`：用于结构化数据的健壮的元数据系统。
3.  `实体 SQL`：用于查询概念模型的查询语言。

此外，还有一些工具允许您从设计架构中将 CLR 代码生成为应用中的可编程对象。

EDM 设计方案中有三层。这三种模式如下：

1.  `概念模式`：负责定义概念模型。
2.  `存储模式`：负责定义存储模型。
3.  `映射模式`：负责将概念模型映射到存储模型。

![9781430243809_Fig06-01.jpg](img/9781430243809_Fig06-01.jpg)

图 6-1。EDM 设计模式层

实体框架和 WCF 数据服务等 ADO.NET 组件使用这些模式将代码或设计器中创建的概念模型映射到物理数据存储，然后允许在映射的模型上执行 CRUD 操作。在本章的后续章节中，您将详细了解 EDM 的组件。

## 概念模式

实体框架中的概念模型由一种`概念模式定义语言(CSDL)` 管理。在撰写本文时，CSDL v3 是最新的版本。CSDL 是前面部分描述的 EDM 体系结构的重要组成部分。它负责定义概念形式的实体和关系，实体框架运行时使用它将概念模型映射到其物理存储表示。

让我们来看看 CSDL 的结构和属性。下面的代码块说明了包含`Contacts`和`Orders`表的`Store`数据库的 CSDL：

```cs
<Schema Namespace="StoreModel" Alias="Self" xmlns:annotation=" http://schemas.microsoft.com/ado/2009/02/edm/annotation " FontName2">http://schemas.microsoft.com/ado/2008/09/edm ">
  <EntityContainer Name="StoreEntities" annotation:LazyLoadingEnabled="true">
    <EntitySet Name="Contacts" EntityType="StoreModel.Contact" />
    <EntitySet Name="Orders" EntityType="StoreModel.Order" />
    <AssociationSet Name="FK_Orders_Contacts" Association="StoreModel.FK_Orders_Contacts">
      <End Role="Contacts" EntitySet="Contacts" />
      <End Role="Orders" EntitySet="Orders" />
    </AssociationSet>
  </EntityContainer>
  <EntityType Name="Contact">
    <Key>
      <PropertyRef Name="ID" />
    </Key>
    <Property Name="ID" Type="Int32" Nullable="false" annotation:StoreGeneratedPattern="Identity" />
    <Property Name="Name" Type="String" Nullable="false" MaxLength="50" Unicode="true" FixedLength="false" />
    <Property Name="Email" Type="String" MaxLength="50" Unicode="true" FixedLength="false" />
    <Property Name="State" Type="String" Nullable="false" MaxLength="2" Unicode="true" FixedLength="false" />
    <NavigationProperty Name="Orders" Relationship="StoreModel.FK_Orders_Contacts" FromRole="Contacts" ToRole="Orders" />
  </EntityType>
  <EntityType Name="Order">
    <Key>
      <PropertyRef Name="ID" />
    </Key>
    <Property Name="ID" Type="Int32" Nullable="false" annotation:StoreGeneratedPattern="Identity" />
    <Property Name="ContactID" Type="Int32" Nullable="false" />
    <Property Name="Quantity" Type="Int32" Nullable="false" />
    <Property Name="Rate" Type="Decimal" Nullable="false" Precision="18" Scale="0" />
    <NavigationProperty Name="Contact" Relationship="StoreModel.FK_Orders_Contacts" FromRole="Orders" ToRole="Contacts" />
  </EntityType>
  <Association Name="FK_Orders_Contacts">
    <End Role="Contacts" Type="StoreModel.Contact" Multiplicity="1" />
    <End Role="Orders" Type="StoreModel.Order" Multiplicity="*" />
    <ReferentialConstraint>
      <Principal Role="Contacts">
        <PropertyRef Name="ID" />
      </Principal>
      <Dependent Role="Orders">
        <PropertyRef Name="ContactID" />
      </Dependent>
    </ReferentialConstraint>
  </Association>
</Schema>
```

根元素`Schema`包含代表 CSDL v3 的名称空间`http://schemas.microsoft.com/ado/2008/09/edm`。CSDL XML 结构包含了`EntityContainer`元素，它充当了对我们的`Store`模型的实体和关系进行分组的容器。它由两个代表实体实例的`EntitySet`元素（`Contact`和`Order`）和一个代表关系的`AssociationSet`元素组成。

![image](img/sq.jpg)
> **注意**：CSDL 规范正在成为定义概念模型的事实上的标准，它也被 OData 协议所使用。OData CSDL 规范已经在 OASIS（开放规范委员会）的工作草案中。

概念模式支持注释属性，允许您指定附加的行为指令。例如，`LazyLoadingEnabled`属性默认设置为让实体框架执行实体的惰性加载。

### CSDL 与 WCF 数据服务

你将在第 9 章中了解 WCF 数据服务。尽管如此，您应该知道 EDM 也被 WCF 数据服务用来定义使用 CSDL 的概念模型。使用`$metadata`查询表达式查询 WCF 数据服务元数据，返回的结果将是一个 CSDL 文档。

### 存储模式

存储模式与概念模式非常相似，只是它指定了代表相关存储提供者的属性和值。使用由名称空间`http://schemas.microsoft.com/ado/2009/02/edm/ssdl`表示的存储模式定义语言（`SSDL`）来指定存储模式。

下面的代码块使用`SqlClient`（`System.Data`）微软 SQL Server 数据库提供商，表示与`Store`数据库相关联的存储模式。

```cs
<Schema Namespace="StoreModel.Store" Alias="Self" Provider="System.Data.SqlClient" ProviderManifestToken="2008" xmlns:store="http://schemas.microsoft.com/ado/2007/12/edm/EntityStoreSchemaGenerator" xmlns="http://schemas.microsoft.com/ado/2009/02/edm/ssdl">
  <EntityContainer Name="StoreModelStoreContainer">
    <EntitySet Name="Contacts" EntityType="StoreModel.Store.Contacts" store:Type="Tables" Schema="dbo" />
    <EntitySet Name="Orders" EntityType="StoreModel.Store.Orders" store:Type="Tables" Schema="dbo" />
    <AssociationSet Name="FK_Orders_Contacts" Association="StoreModel.Store.FK_Orders_Contacts">
      <End Role="Contacts" EntitySet="Contacts" />
      <End Role="Orders" EntitySet="Orders" />
    </AssociationSet>
  </EntityContainer>
  <EntityType Name="Contacts">
    <Key>
      <PropertyRef Name="ID" />
    </Key>
    <Property Name="ID" Type="int" Nullable="false" StoreGeneratedPattern="Identity" />
    <Property Name="Name" Type="nvarchar" Nullable="false" MaxLength="50" />
    <Property Name="Email" Type="nvarchar" MaxLength="50" />
    <Property Name="State" Type="nvarchar" Nullable="false" MaxLength="2" />
  </EntityType>
  <EntityType Name="Orders">
    <Key>
      <PropertyRef Name="ID" />
    </Key>
    <Property Name="ID" Type="int" Nullable="false" StoreGeneratedPattern="Identity" />
    <Property Name="ContactID" Type="int" Nullable="false" />
    <Property Name="Quantity" Type="int" Nullable="false" />
    <Property Name="Rate" Type="decimal" Nullable="false" />
  </EntityType>
  <Association Name="FK_Orders_Contacts">
    <End Role="Contacts" Type="StoreModel.Store.Contacts" Multiplicity="1" />
    <End Role="Orders" Type="StoreModel.Store.Orders" Multiplicity="*" />
    <ReferentialConstraint>
      <Principal Role="Contacts">
        <PropertyRef Name="ID" />
      </Principal>
      <Dependent Role="Orders">
        <PropertyRef Name="ContactID" />
      </Dependent>
    </ReferentialConstraint>
  </Association>
</Schema>
```

![image](img/sq.jpg)

`Schema`元素上有一个额外的属性`Provider`来指定`SqlClient`提供者。`EntitySet`元素还有附加属性来指定存储类型和数据库模式。

### 映射模式

映射模式充当概念模式和存储模式之间的粘合剂。它是使用一种映射规范语言（`MSL v3`）来指定的。下面的代码块显示了`Store`数据库概念和存储模式的 MSL。

```cs
<Mapping Space="C-S" xmlns="http://schemas.microsoft.com/ado/2008/09/mapping/cs">
  <EntityContainerMapping StorageEntityContainer="StoreModelStoreContainer" CdmEntityContainer="StoreEntities">
    <EntitySetMapping Name="Contacts">
      <EntityTypeMapping TypeName="StoreModel.Contact">
        <MappingFragment StoreEntitySet="Contacts">
          <ScalarProperty Name="ID" ColumnName="ID" />
          <ScalarProperty Name="Name" ColumnName="Name" />
          <ScalarProperty Name="Email" ColumnName="Email" />
          <ScalarProperty Name="State" ColumnName="State" />
        </MappingFragment>
      </EntityTypeMapping>
    </EntitySetMapping>
    <EntitySetMapping Name="Orders">
      <EntityTypeMapping TypeName="StoreModel.Order">
        <MappingFragment StoreEntitySet="Orders">
          <ScalarProperty Name="ID" ColumnName="ID" />
          <ScalarProperty Name="ContactID" ColumnName="ContactID" />
          <ScalarProperty Name="Quantity" ColumnName="Quantity" />
          <ScalarProperty Name="Rate" ColumnName="Rate" />
        </MappingFragment>
      </EntityTypeMapping>
    </EntitySetMapping>
  </EntityContainerMapping>
</Mapping>
```

![image](img/sq.jpg)

这三个 schema 文件都是 Visual Studio 从实体数据模型设计器中自动生成的，并作为嵌入资源存储在项目中，如图[图 6-2](#Fig2)所示。你将在下一章学习实体设计器。

![9781430243809_Fig06-02.jpg](img/9781430243809_Fig06-02.jpg)

# 生成的 EDM 资源

在幕后，Visual Studio 使用 `EDM 生成器工具` `EdmGen.exe` 来生成模式文件。让我们探索使用该工具所需的步骤。

## 电火花加工生成工具

`EdmGen.exe` 工具负责生成 EDM 资源，包括来自概念模式的 EDM 模式和对象类，并为模型预先生成视图。此外，该工具还用于验证模型。

为了检查 `EdmGen` 工具的可用选项，通过在 Windows 8 操作系统的 Search charm 中搜索应用来启动 Visual Studio Tools 命令提示符，如[图 6-3](#Fig3) 所示。

![9781430243809_Fig06-03.jpg](img/9781430243809_Fig06-03.jpg)

[图 6-3。](#_Fig3)定位 VS 工具命令提示符

点击 *VS2012 x86 原生工具命令* App，在命令提示符下，输入 `edmgen /?` 命令。将显示生成资源的选项，如图[图 6-4](#Fig4) 所示。

![9781430243809_Fig06-04.jpg](img/9781430243809_Fig06-04.jpg)

[图 6-4。](#_Fig4)电火花加工发生器工具选项

要生成所有资源，您可以使用命令的 `FullGeneration` 模式，如下面的代码片段所示:

```cs
edmgen.exe /mode:fullgeneration
/c:"Data Source=%server%; Initial Catalog=Store; Integrated Security=True"
/project:EFWebApplication /entitycontainer:StoreEntities /namespace:StoreModel /language:CSharp
```

执行该命令将为数据库 `Store` 以及 C# 中的相关对象类和视图生成 CSDL、SSDL 和 MSL 文件。然后您可以将这些文件添加到您的项目中(在我们的例子中命名为 `EFWebApplication`)。注意，`/c` 选项用于指定 `Store` 数据库的连接字符串信息。

## ADO.NET 元数据

为了允许像 Entity Framework 这样的工具与 EDM 资源交互，ADO.NET 在 `System.Data.Metadata.Edm` 名称空间下提供了元数据服务。命名空间为在应用中描述实体数据模型提供了必要的类型和运行时。

元数据系统有一个相当复杂的层次结构，从基本抽象类 `MetadataItem` 开始。在这一节中，我们将把我们的讨论集中在最相关的方面，为了理解系统如何工作，您必须知道这些方面。元数据系统的详细层次结构可在 `http://msdn.microsoft.com/en-us/library/bb399772.aspx` 的 MSDN 文档中找到。您可以阅读它以获得进一步的指导。

您已经了解到 EDM 允许您定义实体和关系。EDM 中的实体由名称空间 `System.Data.Metadata.Edm` 下的 `EntityType` 类表示，关系由 `AssociationType` 类表示。现在让我们详细探讨一下类型和关系。

### 电火花加工的类型和关系

*ADO.NET 元数据*提供了一个类型系统，构成了实体框架中 EDM 的基础。主要来说，元数据系统公开了两种抽象类型:

1.  `SimpleType`(从 `System.Data.Edm.EdmType` 派生)指定概念原语。在我们的商店模型 CSDL 中，像 `ID` 这样的实体属性代表原始类型。

    ```cs
    <Property Name="ID" Type="Int32" Nullable="false" annotation:StoreGeneratedPattern="Identity" />
    ```

2.  `StructuralType`(源自 `System.Data.Edm.EdmType`)指定复杂类型。在我们的商店模型 CSDL 中，`Order` 实体代表一个结构类型。

```cs
<EntityType Name="Order">
    <Key>
      <PropertyRef Name="ID" />
    </Key>
    <Property Name="ID" Type="Int32" Nullable="false" annotation:StoreGeneratedPattern="Identity" />
    <Property Name="ContactID" Type="Int32" Nullable="false" />
    <Property Name="Quantity" Type="Int32" Nullable="false" />
    <Property Name="Rate" Type="Decimal" Nullable="false" Precision="18" Scale="0" />
    <NavigationProperty Name="Contact" Relationship="StoreModel.FK_Orders_Contacts" FromRole="Orders" ToRole="Contacts" />
  </EntityType>
Relationships are defined using the AssociationType class that derives from the abstract class RelationshipType.
<Association Name="FK_Orders_Contacts">
    <End Role="Contacts" Type="StoreModel.Contact" Multiplicity="1" />
    <End Role="Orders" Type="StoreModel.Order" Multiplicity="*" />
    <ReferentialConstraint>
      <Principal Role="Contacts">
        <PropertyRef Name="ID" />
      </Principal>
      <Dependent Role="Orders">
        <PropertyRef Name="ContactID" />
      </Dependent>
    </ReferentialConstraint>
  </Association>
```

![image](img/sq.jpg) **注** `AssociationType`已经封存，不能进一步继承。

此外，还有另一类受支持的基本类型，称为匿名类型，如 `Collection, Row,` 和 `Ref`。当我们讨论实体 SQL 时，您将了解到这些类型。

## 数据空间枚举器

元数据系统还提供了 `DataSpace` 枚举器来指定是为概念模型(`CSpace` ) 还是为存储模型(`SSpace`)提取类型。您将在下一节看到枚举器的运行。

## 元数据工作空间

ADO.NET 提供了必要的运行时，允许像实体框架这样的工具对 EDM 元数据和资源进行操作。`MetadataWorkspace` (`System.Data.Metadata.Edm`)级就是为此目的而设计的。该类充当来自各种 EDM 资源(如概念、存储和映射架构)的元数据信息的聚合器。然后可以在应用的上下文中使用它来检查 ADO.NET 元数据并执行 CRUD 操作。在下面的练习中，您将回顾加载 EDM 资源的步骤，然后使用 `MetadataWorkspace` 实例检查注册的元数据元素。

### **试用:使用 METADATAWORKSPACE 加载 EDM 资源并检查 ADO.NET 概念和存储元数据**

在本练习中，您将学习使用 `MetadataWorkspace` 类加载概念、存储和映射模式所需的步骤，然后您将检查出现在 `Store` 数据库上下文中的元数据元素。就先决条件而言，您将需要使用 EDM 生成器工具生成的概念、存储和映射模式文件。请遵循以下步骤:

1.  Open your instance of Visual Studio 2012, and create a new ASP.NET Web Application Project named `EFWebApplication`, as shown in [Figure 6-5](#Fig5).

    ![9781430243809_Fig06-05.jpg](img/9781430243809_Fig06-05.jpg)

    [图 6-5。](#_Fig5)新 ASP.NET 网络应用项目

## 2. 在 `EFWebApplication` 项目中创建一个名为 `EDMResources` 的文件夹。将 *EDM Generator Tool* 部分为 `Store` 数据库生成的 CSDL、SSDL 和 MSL 文件放在此文件夹中，如 [图 6-6](#Fig6) 所示。

    ![9781430243809_Fig06-06.jpg](img/9781430243809_Fig06-06.jpg)

    [图 6-6。](#_Fig6) 将模式文件放在项目的 `EDMResources` 文件夹下

## 3. 打开 `Default.aspx` 页面，在 `Page_Load` 方法中编写以下代码：

```cs
private string EDMResourcePath = "∼/EDMResources/";

protected void Page_Load(object sender, EventArgs e)
{
    try
    {
        MetadataWorkspace context = new MetadataWorkspace();
        EdmItemCollection edmItems = new EdmItemCollection(EDMResourcePath);
        context.RegisterItemCollection(edmItems);
        var conceptualTypes = context.GetItems<EdmType>(DataSpace.CSpace);
        PrintTypes(conceptualTypes);
        StoreItemCollection storeItems = new StoreItemCollection(EDMResourcePath);
        context.RegisterItemCollection(storeItems);
        var storageTypes = context.GetItems<EdmType>(DataSpace.SSpace);
        PrintTypes(storageTypes);
    }
    catch (MetadataException exMetadata)
    {
        Response.Write(exMetadata.Message);
    }
    catch (MappingException exMapping)
    {
        Response.Write(exMapping.Message);
    }
}
```

`PrintTypes`方法循环遍历 EDM 类型的只读集合，并将它们打印在页面上——没有什么特别的。

```cs
private void PrintTypes(ReadOnlyCollection<EdmType> edmTypes)
{
    foreach (var type in edmTypes)
    {
        Response.Write(string.Format(
            "Raw: {0}, Model: {1} ",
            type.GetType().FullName,
            type.FullName));
    }
}
```

![image](img/sq.jpg) **注意** 要成功构建代码，您必须在使用代码块时解析适当的引用。您还必须添加对`System.Data`、`System.Data.Entity`和`System.Data.DataSetExtensions`组件的引用，如[图 6-7](#Fig7) 所示。

![9781430243809_Fig06-07.jpg](img/9781430243809_Fig06-07.jpg)

[图 6-7。](#_Fig7) 将参考添加到所需的组件中

当检查代码块时，您会注意到您首先创建了一个`MetadataWorkspace`类的实例。然后，您从 EDM 资源中加载概念模型，并使用`EdmItemCollection`类将它注册到工作区。您可以通过为概念模型指定`DataSpace`枚举器来检索概念元数据类型：

```cs
EdmItemCollection edmItems = new EdmItemCollection(EDMResourcePath);
context.RegisterItemCollection(edmItems);
var conceptualTypes = context.GetItems<EdmType>(DataSpace.CSpace);
```

In a very similar fashion you queried the storage metadata type information using the `StoreItemCollection` class.

```cs
StoreItemCollection storeItems = new StoreItemCollection(EDMResourcePath);
context.RegisterItemCollection(storeItems);
var storageTypes = context.GetItems<EdmType>(DataSpace.SSpace);
```

![image](img/sq.jpg) **注** `EdmItemCollection` 和 `StoreItemCollection` 继承自`ItemCollection`类，负责从 CSDL、SSDL 等资源文件中加载元数据信息。

现在，您已经成功地使用了`MetadataWorkspace`类从 EDM 资源中加载 ADO.NET 元数据，并在应用的上下文中显示这些类型。

## 规范和存储函数

ADO.NET 元数据系统也提供对函数的支持。`EdmFunction`类可用于检查元数据工作空间中的函数。*规范函数*是概念模型的定义部分，每个常用的规范函数，比如`Count`，对于特定于提供者的存储模型都有一个等价的函数。

到目前为止，您已经看到了 EDM 是一种强大的机制，可以将您的数据模型从存储提供者中分离出来，以及如何使用 EDM 在代码中对数据建模。实体数据建模中唯一缺少的元素是查询构造的存在，它将允许您查询概念模型。*实体 SQL* 填补了这一空白。在下一节中，将向您介绍实体 SQL。您将意识到它与原生结构化查询语言(如 T-SQL)有多么不同。

## 实体 SQL 简介

实体 SQL 只允许您查询概念模型(读取 EDM 抽象)。它独立于提供者，将 EDM 类型和集合视为一等公民。尽管它具有类似 SQL 的特征，但它并不完全是 SQL。例如，下面的查询表达式表示从使用`Store`数据库生成的`StoreEntities`数据上下文中获取`Order`数据：

```cs
StoreEntities.Orders
```

您可以使用`ObjectContext`类和`ObjectQuery<T>`接口执行查询表达式，如下面的代码示例所示，以获取存储在`Orders`表中的数据：

```cs
using (ObjectContext context = new ObjectContext(connectionString, "StoreEntities"))
{
    context.Connection.Open();
    string queryOrders = "StoreEntities.Orders";
    foreach (Order order in new ObjectQuery<Order>(queryOrders, context))
    {
        //TODO: perform operations on the type
    }
}
```

在 T-SQL 中，这大致相当于执行以下查询：

```cs
SELECT * FROM Orders
```

从语法上讲，您会注意到实体 SQL 对集合有一流的支持。您可以使用“`.`”操作符在集合的属性之间导航。此外，与 T-SQL 的一个主要区别是，实体 SQL 集合表达式不是上下文驱动的，而是被统一处理的。

表达式将隐式生成实体的所有属性。如果您需要特定的属性来限定`select`操作，那么您可以使用行实体 SQL 函数。对`Orders`使用`ROW`匿名结构的查询可能如下所示：

```markdown
`ROW`关键字表示一个行实例。

除了对象上下文服务之外，还可以使用实体客户端提供程序来执行实体 SQL 查询。实体客户机提供程序是作为`System.Data`名称空间的一部分提供的，它提供了对底层本地数据库提供程序的抽象。以下代码块使用实体客户端提供程序执行前面的提取订单查询:

```cs
using (EntityConnection connection = new EntityConnection("name=StoreEntities"))
{
    string query = "SELECT VALUE Order FROM StoreEntities.Orders AS Order";
    using (EntityCommand command = new EntityCommand(query))
    {
        using (DbDataReader reader = command.ExecuteReader())
        {
            while (reader.Read())
            {
                //TODO
            }
        }
    }
}
```

The Entity Client provider allows querying the conceptual model in a persistence-ignorant fashion. However, it would be a very rare circumstance that you would need to query the conceptual model directly using Entity SQL and Entity Client, since most of it would be handled by Entity Framework while you focus on the presentation and business logic. Nevertheless, it is useful to understand the underlying concepts.

## 摘要

本章讨论的概念将对你学习构建数据驱动应用的实体框架特性非常有用。在本章中，您学习了 EDM 架构，并了解了如何利用 about 元数据系统从 EDM 资源加载元数据信息。还向您简要介绍了实体 SQL 的概念。
```