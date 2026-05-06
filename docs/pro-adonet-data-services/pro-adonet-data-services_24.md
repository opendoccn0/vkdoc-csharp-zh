# 由于 SOAP 端点现在使用了一个实现了 `EMqanu]^ha8P:` 接口的数据层，因此可以将注意力集中在构建数据服务端点上。公开一个使用 LINQ to SQL `@]p]?kjpatp` 的数据服务，对于读取（可查询）功能来说相当简单，但需要额外的工作来实现创建、更新和删除功能。这是因为 LINQ to SQL 并未原生实现 `EQl`]pa]^ha` 接口。因此，实现数据服务将分为两个练习：首先，创建一个只读端点；其次，实现 `EQl`]p]^ha` 接口以提供写入功能。

为了使新端点的组件架构与现有的 SOAP 端点保持一致，我们将把数据服务实现（`@]p]Oanre_a8P:` 类）放在与 SOAP 服务实现类（`?qopkianI]j]caiajp` 类）相同的程序集中，并将服务主机指向此程序集中的实现。

### 练习 4-3：为客户服务添加 ADO.NET 数据服务端点

在本练习中，您将为上一个练习中完成的重构客户服务添加一个 ADO.NET 数据服务端点，以将客户数据公开为可查询（只读）的数据服务。您还需要创建一个新的测试客户端控制台应用程序，用于调用数据服务，这些调用与 SOAP 测试客户端的调用相对应。本练习的最终代码可以从 Apress 网站下载（`dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà`）。

1.  打开在练习 4-2 中创建的解决方案。右键单击服务主机网站（`=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop`），然后选择 **添加新项**。选择 **ADO.NET 数据服务** 项模板，并将服务文件命名为 `?qopkian@]p]Oanre_a*or_`。Visual Studio 将创建两个文件：服务的主机文件（`?qopkian@]p]Oanre_a*or_`）和服务实现文件，后者会自动生成在服务主机的 `=ll[?kà` 文件夹中。

2.  为了保持架构的一致性（以及我们需要引用原始业务实体这一事实），我们将把数据服务的服务实现放到现有的服务实现项目中。将 `?qopkian@]p]Oanre_a*_o` 文件从 `=ll[?kà` 文件夹拖放到现有的服务实现项目（`=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oanre_aEilhaiajp]pekj`）中。

3.  在服务实现项目中，为 `Ouopai*@]p]*Hejm`、`Ouopai*@]p]*Oanre_ao` 和 `Ouopai*Oanre_aIkàh*Sa^` 添加三个 .NET 组件引用。这些引用分别对应 LINQ to SQL、ADO.NET 数据服务和 WCF Web 子系统。

4.  打开 `?qopkian@]p]Oanre_a*_o` 文件，选中整个 `?qopkian@]p]Oanre_a` 类，右键单击，然后选择 **环绕** → **namespace**。将在服务实现周围创建一个命名空间代码块。将命名空间更改为 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oanre_aEilhaiajp]pekj`，这是服务实现程序集的根命名空间。

5.  打开生成的 `?qopkian@]p]Oanre_a*or_` 文件，并将 `Oanre_a` 属性中的文本更改为 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oanre_aEilhaiajp]pekj*?qopkian@]p]Oanre_a`。这将使我们的数据服务端点的服务主机文件指向服务实现项目中的 `?qopkian@]p]Oanre_a`（该文件已被网站引用）。

6.  删除 `=ll[?kà` 目录，因为我们的服务实现包含在另一个项目中。

7.  在服务实现项目中，添加对 `=lnaoo*@]p]*Oanre_ao*?qopkian*@]p]*Hejm` 项目的项目引用，该项目包含您的可查询 LINQ to SQL 层。在 `?qopkian@]p]Oanre_a*_o` 文件的顶部，将 `qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7` 添加到声明列表中。

8.  找到 `?qopkian@]p]Oanre_a` 类顶部的 `PK@K` 注释，并将此注释块替换为 `?qopkian@]p]^]oa@]p]?kjpatp`。这将使数据服务指向我们的 LINQ to SQL 可查询数据上下文。此时，请检查服务实现是否成功生成。

9.  删除 `Ejepe]hevaOanre_a` 方法中的注释，并向该方法添加以下两行代码，以允许客户端查询数据服务中的所有实体：
```
_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hh%
_kjbec*OapOanre_aKlan]pekj=__aooNqha$&(Oanre_aKlan]pekjNecdpo*=hh%
```

10. 因为我们在数据访问层中使用的是 LINQ to SQL 而不是 LINQ to Entities，所以 ADO.NET 数据服务默认不知道我们实体集的键是什么。要启用此功能，我们必须修饰自动生成的 `P]^ha8P:` 类，在数据上下文中标识主键和外键。为此，首先在 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm` 项目中添加一个对 `Ouopai*@]p]*Oanre_ao*?heajp` 程序集的 .NET 组件引用。然后，向此项目添加一个名为 `?qopkian@]p]^]oa@]p]?kjpatp*_o` 的新类。此文件将包含对由 LINQ to SQL 设计器生成的自动生成 `P]^ha8P:` 类的分部类。

11. 我们将向新创建的分部类中添加一些额外的代码，这将使我们能够向 LINQ to SQL 生成的类添加数据服务键属性，而无需修改生成的代码。这种方法也意味着我们可以重新生成 LINQ to SQL 类而不会丢失我们的代码。修改新创建的 `?qopkian@]p]^]oa@]p]?kjpatp*_o` 中的代码，使其类似于清单 4-2 中的代码。

**清单 4-2.** *为 ADO.NET 数据服务连接键的 LINQ to SQL 分部类代码*
```
qoejcOuopai*@]p]*Oanre_ao*?kiikj7
j]iaol]_a=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm
{
    [@]p]Oanre_aGau$?qopkianÈ%]
    lq^he_l]npe]h_h]oo?qopkian
    {
    }
    [@]p]Oanre_aGau$CajànÈ%]
    lq^he_l]npe]h_h]ooCajàn
    {
    }
    [@]p]Oanre_aGau$O]hqp]pekjÈ%]
    lq^he_l]npe]h_h]ooO]hqp]pekj
    {
    }
}
```

12. 打开服务主机中的 `sa^*_kjbec` 文件。请注意，将数据服务添加到服务主机后，会自动在 `8ouopai*Oanre_aIkàh+:` 配置节中添加一个条目，内容为 `8oanre_aDkopejcAjrenkjiajp]olJap?kil]pe^ehepuAj]^hà9pnqa+:`。此配置设置使 WCF 服务主机能够使用 ASP.NET 的功能，例如成员资格和角色。虽然我们不打算在本练习中实现 ASP.NET 的任何功能，但我们将保持此设置开启；然而，这意味着我们必须对原始的 SOAP 服务实现进行一个小改动以启用 ASP.NET 兼容性，因为 SOAP 和 REST 端点都在同一个进程中托管。要启用此功能，请导航到 `?qopkianI]j]caiajp` 类，并在类定义的顶部添加以下属性：
```
[=olJap?kil]pe^ehepuNamqenaiajpo$NamqenaiajpoIkà9=olJap?kil]pe^ehepuNamqenaiajpoIkà*=hhksà%]
```

13. 生成解决方案，确保服务正在运行，然后运行调用原始 SOAP 服务的原始测试客户端。这应该会产生与上一个练习相同的结果，证明现有客户端不会因 SOAP 服务实现的更改而中断。

14. 从服务主机网站中选择 `?qopkian@]p]Oanre_a*or_` 文件，右键单击，然后选择 **在浏览器中查看**。如果新的数据服务端点成功运行，您应该会在浏览器中看到如图 4-9 所示的输出。这显示了由 ADO.NET 数据服务和 LINQ to SQL 呈现的三个实体集。

![图 27](img/index-144_1.jpg)



**图 4-9.** *从浏览器视角查看的客户服务 REST 端点*

15. 构建完数据服务后，我们现在需要创建一个新的测试客户端，以复制 SOAP 端点的结果。打开命令提示符，在 `?6X SEJ@KSOXIe_nkokbp*JAPXBn]iaskngXr/*1` 文件夹内执行 `@]p]Or_Qpeh` 命令。以 `@]p]Or_Qpeh*ata +kqp6?qopkian@]p]Oanre_a*_o+qne: dppl6++hk_]hdkop6-034+=lnaoo*@]p]*Oanre_ao* ?qopkianOanre_a*Dkop+?qopkian@]p]Oanre_a*or_` 格式执行该命令。这将生成一个数据服务代理，供测试客户端控制台应用程序使用。

16. 在解决方案资源管理器中，右键单击 `?heajp` 文件夹，然后选择“添加新项目”。选择控制台应用程序模板，并将项目命名为 `=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]?heajp`。从上一步获取生成的 `?qopkian@]p]Oanre_a*_s-` 文件，通过将该文件从其所在文件夹拖放到新创建的项目中，将其添加到项目中。为 `Ouopai*@]p]*Oanre_ao*?heajp` 程序集添加一个 .NET 组件引用。

17. 在新创建的测试客户端中，打开 `Lnkcn]i*_o` 文件，并修改代码，使其与清单 4-3 中显示的代码一致。

**清单 4-3.** *数据服务测试客户端的代码*

```
qoejcOuopai7
qoejcOuopai*Hejm7
qoejcOuopai*@]p]*Oanre_ao*?heajp7
qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7
j]iaol]_a=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]?heajp
w
_h]ooLnkcn]i
w
op]pe_rkeÌ]ej$opnejcWY]nco%
w
ejpè9-7
opnejch]opj]ia9Oiepd7
++jkpa6pdaoanre_aQNEeolkejpejcpkhk_]hdkop6-034*
++Ebukqnsa^àrahkliajpoanranklajokj]èbbanajplknp
++ukqsehhjaàpk_d]jcapdeo*
?qopkian@]p]^]oa@]p]?kjpatp`]p]Oanre_a9
jas?qopkian@]p]^]oa@]p]?kjpatp$jasQne$dppl6++hk_]hdkop6-034+
=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+
?qopkian@]p]Oanre_a*or_%%7
?kjokha*SnepaHeja$?]hhpkcap_qopkian^uè%7
++cappdabenop_qopkiansepdè-knjqhhebjkjanapqnjà*
?qopkian_qopkian9$bnki_ej`]p]Oanre_a*?qopkiano*
Atl]j`$O]hqp]pekj%*Atl]j`$Cajàn%
sdana_*?qopkianÈ99eòaha_p_%*BenopKn@ab]qhp$%7
?kjokha*SnepaHeja$
opnejc*Bkni]p$@ap]ehobkn_qopkianè6w,y(è%%7
eb$_qopkian9jqhh%
w
?kjokha*SnepaHeja$opnejc*Bkni]p$J]ia6w,yw-yw.y(
@]pakb>enpd6w/y(Cajàn6w0y(
_qopkian*O]hqp]pekj*O]hqp]pekj@ao_nelpekj(
_qopkian*BenopJ]ia(_qopkian*H]opJ]ia(
_qopkian*@]paKb>enpd(_qopkian*Cajàn*CajànJ]ia%%7
y
?kjokha*SnepaHeja$%7
?kjokha*SnepaHeja$?]hhpkcap_qopkiano^uh]opj]ia%7
++cap]hh_qopkianosdanapdah]opj]iaamq]hoOiepd
]j`napqnjpdanah]paò]hqp]pekj]j`cajànajpepuoapo
r]n_qopkiano9bnki_ej`]p]Oanre_a*?qopkiano*
Atl]j`$O]hqp]pekj%*Atl]j`$Cajàn%
sdana_*H]opJ]ia99h]opj]ia
oaha_p_7
bkna]_d$?qopkian_ej_qopkiano%
w
?kjokha*SnepaHeja$
opnejc*Bkni]p$@ap]ehobkn_qopkianè6w,y(_*?qopkianÈ%%7
?kjokha*SnepaHeja$
opnejc*Bkni]p$J]ia6w,yw-yw.y(@]pakb>enpd6w/y(Cajàn6
w0y(
_*O]hqp]pekj*O]hqp]pekj@ao_nelpekj(_*BenopJ]ia(_*H]opJ]ia(_*@]paKb>enpd(
_*Cajàn*CajànJ]ia%%7
y
y
y
y
```

18. 将新测试客户端项目设置为启动项目，生成解决方案，然后运行控制台应用程序。控制台应用程序应如图 4-10 所示运行，镜像 SOAP 测试客户端发出的读取调用。

![Image 28](img/index-147_1.jpg)

**图 4-10.** *从新数据服务端点检索数据的测试客户端*

#### 在客户数据服务中实现写入操作

在创建了一个使用 LINQ to SQL 数据访问层并公开只读功能的 ADO.NET 数据服务端点后，我们现在需要公开用于创建、更新和删除操作的写入功能。这要求 LINQ to SQL 的 `@]p]?kjpatp` 类实现 `EQl`]p]^ha`，ADO.NET 数据服务使用该类来执行写入操作。



为了在 LINQ to SQL 数据上下文（即`IUpdatable`实现）上实现`IUpdatable`接口，需要将代码放置在生成的数据上下文的局部类中，这样重新生成数据上下文时就不会移除我们的代码。

ADO.NET Data Services 会查找此接口的实现，而该实现要求你反射正在更新的对象，并对数据上下文进行必要的调用。表 4-1 描述了`IUpdatable`接口中的方法，这些方法将在练习 4-4 中使用 LINQ to SQL 数据上下文实现。

**表 4-1.** `IUpdatable`方法及其用途

| 方法名 | 描述 |
| --- | --- |
| `AddReferenceToCollection` | 将资源添加到给定的集合导航属性中 |
| `ClearChanges` | 清除对底层存储中实体所做的所有更改 |
| `CreateResource` | 当数据服务尝试通过 HTTP POST 添加资源时调用 |
| `DeleteResource` | 当数据服务尝试通过 HTTP DELETE 删除资源时调用 |
| `GetResource` | 获取`IUpdatable`查询中指定的资源（用于合并语义） |
| `ResetResource` | 替换`IUpdatable`查询中指定的资源（用于替换语义） |
| `SetValue` | 使用给定值设置指定属性的值 |
| `GetValue` | 获取指定属性的值 |
| `SaveChanges` | 保存底层存储中的所有更改 |
| `SetReference` | 设置导航属性的值 |
| `ResolveResource` | 基于资源返回对象的实例 |
| `RemoveReferenceFromCollection` | 从给定的集合导航属性中移除资源 |

我们需要调用现有的业务逻辑层，以确保这些写操作的 SOAP 和 REST 端点之间共享重要的业务规则。

这将在 ADO.NET Data Services 实现代码中通过编写一个更改拦截器来实现，该拦截器将调用现有的业务逻辑层。

**注意** 我们会以类似于编写更改拦截器的方式，使用查询拦截器为 HTTP GET 请求实现业务逻辑。

当前的客户应用程序业务逻辑层封装了特定业务流程的业务逻辑。在客户服务中，绝大多数业务规则都包含在尝试持久化（添加或更新）客户实体时。这些业务规则会验证正在持久化的客户实体。虽然在我们的示例客户服务中这些规则相当简单，但在实际场景中它们可能非常复杂。例如，持久化一个客户可能包括一个通过工作流授权新客户的业务流程。

在许多业务逻辑层中，业务规则与对数据访问层的调用紧密耦合；换句话说，客户业务流程的消费者会调用`Persist`方法，并同时执行业务规则和（如果成功）对数据访问层的调用，以添加或更新客户记录。为了使 ADO.NET Data Services 实现能够利用这些业务规则，它们需要在不进行数据访问调用的情况下对客户端可访问，因为 ADO.NET Data Services 实现本身具有调用内置数据源的能力。实现更新拦截器允许我们在执行数据访问工作之前执行业务规则，并在必要时停止数据访问调用。

最终的客户服务架构，同时公开 SOAP 和 REST 端点，如图 4-11 所示。

**图 4-11.** *最终的客户服务架构*

```
ServiceHost<T>
DataServiceHost<T>
Service Contracts
Service Contracts
ICustomerManagement
IRequestHandler
Service Implementation
Service Implementation
Customer Data Contracts
CustomerManagement
CustomerDataService
Business Process Layer
CustomerProcess
Data Access Layer
CustomerModel
```



### CustomerData

### 可查询数据层

`CustomerDataContext`

`SQL`

`Database`

**143**

**144**

