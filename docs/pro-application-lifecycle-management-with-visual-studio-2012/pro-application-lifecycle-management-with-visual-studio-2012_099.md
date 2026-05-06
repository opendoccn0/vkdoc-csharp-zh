# 克隆环境与网络隔离

当然，克隆机器可能会产生副作用，尤其是在启动同一类型环境的多个实例时。解决此问题的方法是使用网络隔离来创建隔离环境。

## 网络隔离

为了解决克隆环境带来的问题，`Lab Management`允许我们创建隔离环境。简单来说，隔离环境就是一个具有托管网络的实验室环境。当使用网络隔离创建环境时，环境中的机器被放置在一个私有子网中，这样其他包含冲突组件的正在运行的环境可以彼此独立地工作。Figure 23-1 展示了一个原始环境被克隆的示例。使用网络隔离后，内部地址（以及所有其他配置数据）是相同的，但外部地址是唯一的。

![9781430243441_Fig23-01.jpg](img/9781430243441_Fig23-01.jpg)

Figure 23-1. 隔离环境

### 组件

现在我们已经介绍了`Lab Management`的主要功能，接下来让我们看看支持这些功能的组件。

### 测试控制器

`Test Controller`是一个负责控制测试执行的服务。它可以用于控制负载测试（我们在自动化测试章节中介绍过），也可以用于管理自动化测试运行（这是我们在实验室环境中使用它的方式）。每个与`Lab Management`一起使用的`Test Controller`都绑定到一个`TFS Team Project Collection`，但可以被该项目集合中的任何项目使用。

### 测试代理

`Test Agent`是安装在测试机器上的一个服务，它支持三件事：

*   **测试执行。** 机器上运行的测试由`Test Agent`管理（包括下载测试程序集和测试依赖项等操作）。
*   **数据收集。** `Test Agent`根据测试运行的配置收集数据。
*   **部署工作流执行。** 如果机器是构建-部署-测试工作流的一部分，`Test Agent`将执行工作流的部署部分。

在`Visual Studio 2012 Lab Management`中，当从`Microsoft Test Manager`创建新的实验室环境时，`Test Agent`会自动部署。`Test Agent`始终连接到一个`Test Controller`。

`Test Agent`可以配置为交互式运行测试（通常用于运行 UI 测试）或根据需要以非交互方式运行。如果可能，您应该将`Test Agent`作为服务运行，以避免测试机器在用户登录状态下运行。

### System Center Virtual Machine Manager

如果我们想直接从`MTM`为实验室环境创建新的虚拟机，则需要`System Center Virtual Machine Manager`（`SCVMM`）组件。

`SCVMM`客户端也必须安装在`Team Foundation Server Application Tier`上，以启用`SCVMM Lab Management`功能。

`Lab Management 2012`支持`SCVMM`的`2008 R2`和`2012`版本。

### 架构

基于以上内容，我们现在可以查看`Lab Management`的完整架构。Figure 23-2 展示了组件及其用例。

![9781430243441_Fig23-02.jpg](img/9781430243441_Fig23-02.jpg)

Figure 23-2. Lab Management 架构

![image](img/sq.jpg) **注意** 有关如何设计实验室的更多详细信息，请参阅 MSDN 上的“规划您的实验室”（[`msdn.microsoft.com/en-us/library/ff756575(v=vs.110).aspx`](http://msdn.microsoft.com/en-us/library/ff756575(v=vs.110).aspx)）。

## 为 Kangreen 设置 Visual Studio Lab Management

现在，我们将为`Kangreen`构建`Lab Management`基础设施，以增强其测试流程。基于对`Lab Management`功能的理解，`Kangreen`不想错过该产品的任何部分，并要求进行如 Figure 23-3 所示的设置。

![9781430243441_Fig23-03.jpg](img/9781430243441_Fig23-03.jpg)

Figure 23-3. Kangreen 实验室环境拓扑

### 安装和配置测试控制器

让我们从安装`Test Controller`开始。正如我们本章前面所讨论的，`Test Controller`负责将实验室环境与`TFS`集成。安装本身是一个直接的过程；最重要的是要考虑`Test Controller`应该安装在哪里。如果您只需要一个`Test Controller`，那么您可以将其安装在`Build Controller`（如果有的话）所在的同一台机器上。

安装完成后，必须配置`Test Controller`以注册到`Team Project Collection`，如 Figure 23-4 所示。

![9781430243441_Fig23-04.jpg](img/9781430243441_Fig23-04.jpg)

Figure 23-4. 测试控制器配置

### 安装和配置 Hyper-V 和 SCVMM

为了支持快照和从模板创建新的实验室环境，下一步是启用`Hyper-V`并在`TFS`环境中安装`System Center Virtual Machine Manager`（`SCVMM`）。高级安装步骤如下：

1.  在虚拟化服务器上启用`Hyper-V`角色。
2.  在虚拟化服务器上安装和配置`SCVMM`服务器和`SCVMM`管理控制台。

![image](img/sq.jpg) **注意** 我们建议为每个团队项目集合使用单独的主机组。我们还建议为每个团队项目集合配置一个库共享，因为这样可以更好地控制哪些虚拟机和模板被哪个集合使用。

3.  在`TFS`应用层上安装`SCVMM`客户端。这启用了`TFS`和`SCVMM`之间的集成。

有关如何设置`Lab Management`的详细描述，请参阅关于配置和管理`Lab Management`的产品文档¹。

### 为 Lab Management 配置 TFS

设置好`SCVMM`后，我们现在可以配置`TFS`，以便为`Team Project Collection`及其`Team Projects`启用`Lab Management`功能。要启用`Lab Management`，请执行以下操作：

1.  为`Team Foundation Server`启用`Lab Management`（参见 Figure 23-5）。

![9781430243441_Fig23-05.jpg](img/9781430243441_Fig23-05.jpg)

Figure 23-5. TFS Lab Management 配置

    a.  打开`TFS Administration Console`并转到`Lab Management`选项卡。
    b.  提供`SCVMM`服务器的名称。
    c.  提供用于将`TFS`服务帐户预配到`SCVMM Administrators`角色的`SCVMM`凭据。

![image](img/sq.jpg) **注意** 提供的凭据必须是`SCVMM Administrators`角色的成员。

    d.  提供有关网络隔离的信息。

`TFS`服务帐户需要具有在提供的`DNS`区域中注册`DNS`别名的权限。

2.  为每个`Team Project Collection`启用`Lab Management`（参见 Figure 23-6）。

![9781430243441_Fig23-06.jpg](img/9781430243441_Fig23-06.jpg)

Figure 23-6. TFS Lab Management 团队项目集合配置

    a.  打开`TFS Administration Console`，选择要配置的`Team Project Collection`，然后选择`Lab Management`选项卡。
    b.  提供要用于团队项目的库共享和主机组。
    c.  提供一个服务帐户。

![image](img/sq.jpg) **注意** 此帐户必须是域帐户，并且应具有有限的权限，因为它可用于在测试和构建代理上运行构建工作流。

### 环境

`Lab Management`环境是一组定义实验室环境的属性，通过



