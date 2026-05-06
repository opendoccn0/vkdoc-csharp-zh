# Team Foundation Server Power Tools

`Team Foundation Server Power Tools` 会安装 `Visual Studio Team System Process Editor`，这是一个流程模板编辑器，用于在 `Visual Studio IDE` 中编辑 TFS 流程模板（参见图 7-12）。

![9781430243441_Fig07-12.jpg](img/9781430243441_Fig07-12.jpg)

图 7-12. 在 `Visual Studio` 中使用 `Process Editor` 编辑流程模板

## 流程模板的常见调整

人们在流程模板中最常修改的内容是什么？这取决于你的需求，因此我们建议你在开始自定义模板之前，仔细考虑自己的需求。你应该通过进行 ALM 评估来收集信息，以帮助明确这些需求，例如第 4 章中概述的方法。由于流程模板是你 ALM 流程的体现，理解你的工作方式是非常有意义的。你的组织有哪些需求？在你的 Bug 中，哪些信息是重要的？你如何处理变更请求？你如何处理需求？

进行一次评估，针对评估结果举办一些研讨会，讨论你对流程模板的需求。然后选择一个项目来试用该流程模板并观察结果。在试点之后，你可能需要调整模板，但这完全没问题；这正是试点的目的。

以下是我们与客户合作时通常更新的模板中最常见的部分。

### 工作项类型

你可以使用 Microsoft 在 TFS 中随两个 MSF 模板或 Scrum 模板提供的工作项类型。但如前所述，我们认为应该真正考虑组织自身的需求，并对这些类型进行调整。你的组织可能需要更多的工作项，或者需要扩展它们所需的信息。如果你的项目经理使用 `Microsoft Office Project`，你可能需要更改 TFS 中的字段与 `Project` 中字段之间的映射。另一个需要考虑的是工作项的流程。你组织中的流程是怎样的？Bug 可以在哪些状态之间转换？Microsoft 在创建项目时会提供一组默认的工作项实例。这些实例代表了所有项目中需要完成的任务。你的组织可能对默认工作项有不同的需求。

### 工作项查询

你需要查询工作项的哪些信息？如果你对工作项做了很多更改，你可能还需要更改查询，以便它们反映这些更改。你的 ALM 流程需要哪些查询？在图 7-13 中，你可以看到 `Visual Studio Scrum` 模板的查询。

![9781430243441_Fig07-13.jpg](img/9781430243441_Fig07-13.jpg)

图 7-13. `Visual Studio Scrum` 中的工作项查询

### 报表

这是我们大多数客户都修改过的内容。Microsoft 模板中的报表非常出色。图 7-14 展示了其中一个报表，它显示了项目中剩余的工作量。这个报表以及其他一些报表将在本书的其他部分进行更详细的解释。在选择你需要哪些报表和信息时，我们再次回到这样一个事实：这需要你与项目团队以及利益相关者和管理人员进行讨论。在你的 ALM 流程中，哪些信息对不同的角色很重要？管理人员需要看到什么？我们如何向团队提供关于项目状态的出色反馈？

![9781430243441_Fig07-14.jpg](img/9781430243441_Fig07-14.jpg)

图 7-14. MSF for Agile 中的一个报表，显示项目中剩余的工作量

### 区域和迭代

区域和迭代是很有趣的概念。迭代正如其名：重复执行某些操作，通常将前一次的结果作为输入。我们使用迭代来命名项目的时间维度（版本、项目、冲刺等）。我们可以随意命名它们，也可以根据需要嵌套它们并构建迭代层次结构。

随着 `Team Foundation Server 2012` 的推出，我们现在还可以为迭代设置日期！这听起来可能没什么大不了的，但让系统了解迭代日期，使得 TFS 能够自动创建燃尽图，或者向我们显示 `当前` 迭代的工作项，而无需我们指定当前是什么。

区域通常用于表示产品区域或功能。一个客户使用以其项目中的窗口或 Web 窗体命名的区域。另一个客户则将其用于系统中的每个组件。

我们可以使用区域和迭代来标记项目的特定部分。这些概念非常灵活，我们可以自由地按需使用它们。所有工作项之后都可以同时标记一个区域和一个迭代。根据你的 ALM 流程，你可能会出于各种原因使用它们。如果你使用 RUP 运行项目，你可能希望以 RUP 的各个阶段来命名迭代。然后，你可以根据需要在每个阶段下嵌套迭代。图 7-15 展示了一个可能的示例。如果在项目过程中，某个阶段需要更多的迭代，我们可以简单地添加它们。

![9781430243441_Fig07-15.jpg](img/9781430243441_Fig07-15.jpg)

图 7-15. 管理迭代

如何使用这两种分类完全取决于你。在我们看来，它们非常有用。它们为你设置项目提供了极大的自由度，因此我建议你充分利用它们。

### 修改工作项

Microsoft 鼓励我们修改流程模板。我们发现值得修改的一个重要部分是工作项。我们见过的许多组织在其工作项中需要的信息，在 Microsoft 的三个模板中都没有提供。在这些情况下，我们调整了工作项以更好地适应组织。在所有案例中，结果都非常成功。我们修改的一个方面是工作项的流程。

## 如何打开流程模板

如果需要，我们可以从头开始创建一个全新的流程模板，但修改现有模板要容易得多。首先，我们需要从 TFS 服务器下载流程模板。在 `Team Explorer` 中，转到设置，然后在 `团队项目集合` 下方选择 `流程模板管理器`（参见图 7-16）。

![9781430243441_Fig07-16.jpg](img/9781430243441_Fig07-16.jpg)

图 7-16. 从 `Team Explorer` 启动 `流程模板管理器`

选择一个流程模板进行下载，在 `流程模板管理器` 中单击 `下载`（参见图 7-17），然后选择一个位置来下载流程模板。完成后关闭 `流程模板管理器`。

![9781430243441_Fig07-17.jpg](img/9781430243441_Fig07-17.jpg)

图 7-17. 使用 `Process` 编辑流程模板

要修改刚刚下载的流程模板，请转到 `Visual Studio` 中的 `工具` 菜单，然后启动 `流程模板编辑器`（参见图 7-18）。你将看到多个可供编辑的选项。如你所见，你可以选择编辑下载的 `流程模板` 文件，或者从服务器中选择一个项目。选择后者，你将编辑当前已安装的流程模板，从而更改所有将来使用该模板创建的项目。

![9781430243441_Fig07-18.jpg](img/9781430243441_Fig07-18.jpg)

图 7-18. 从 `Visual Studio` 启动 `流程模板编辑器`



编辑完下载的流程模板后，你可以对其进行重命名，并作为新的流程模板上传到服务器，使其对所有新团队项目可用。

## 工作项字段

TFS 中默认工作项的字段包含大量信息。但有时（实际上相当频繁）你需要包含更多（或删除一些）字段，以便工作项更好地适应你的组织。你可以通过使用流程模板编辑器来完成此操作。在图 7-19 中，你可以看到 Microsoft Scrum 模板中产品待办项（Product Backlog Item）的字段。你可以看到它们的名称、数据类型以及 `Ref Name`。

![9781430243441_Fig07-19.jpg](img/9781430243441_Fig07-19.jpg)

图 7-19.  Microsoft Scrum 模板中 PBI 工作项的字段

如果你双击某个字段，将弹出字段定义对话框，如图 7-20 所示。通过此对话框，你可以更改字段本身的各个方面。

![9781430243441_Fig07-20.jpg](img/9781430243441_Fig07-20.jpg)

图 7-20.  字段定义对话框

你可以向字段添加不同类型的规则，如图 7-21 所示。

![9781430243441_Fig07-21.jpg](img/9781430243441_Fig07-21.jpg)

图 7-21.  一个 Bug 工作项工作流示例

因此，如果你愿意，可以控制哪些值可以插入到字段中，并添加其他约束。

要更改工作项的布局，请使用“布局”选项卡（参见图 7-22）。起初这可能看起来有点复杂，但一旦你开始尝试，你会发现如果你愿意，进行彻底的改造是相当容易的。

![9781430243441_Fig07-22.jpg](img/9781430243441_Fig07-22.jpg)

图 7-22.  我们工作项的布局编辑器

选择“预览表单”以查看你的更改（参见图 7-23）。

![9781430243441_Fig07-23.jpg](img/9781430243441_Fig07-23.jpg)

图 7-23.  预览布局

## 工作项工作流

你可以向工作项添加工作流。例如，Bug 工作项有一个 `State` 字段，状态在其中流经不同级别。在此字段中，你可以设置 Bug 的状态。它可以是活动、已关闭、已解决等。一个典型的工作流可能如图 7-24 所示。

![9781430243441_Fig07-24.jpg](img/9781430243441_Fig07-24.jpg)

图 7-24.  一个 Bug 工作项工作流示例

在此示例中，你可以看到 Microsoft Scrum 中 Bug 工作项的工作流。这个特定的工作项可以具有以下五种状态之一：新建、已批准、已提交、已完成或已移除。Bug 可以通过以下方式在这些状态之间转换：

*   新建 到 已批准
*   新建 到 已移除
*   已批准 到 已提交
*   已批准 到 已移除
*   已提交 到 已完成
*   已移除 到 新建

你也可以让工作流中发生自动转换。如果由于新的测试显示代码中仍存在一些错误而重新打开已关闭的 Bug，你可以自动将 Bug 重新分配给关闭它的人。这样，你可以节省一些工作，因为你无需亲自去找那个人。

## Web 访问自定义

我们现在已经了解了如何自定义流程模板，特别是工作项表单和工作流。如果我们对工作项类型进行了更改，我们可能也希望在 Web 访问 UI 中反映出来。可以更改 Web UI 的许多方面，我们将在以下部分中介绍最常见的场景。

### 使用 WITAdmin 更改 Web 访问 UI

要对 Web 访问进行更改，你需要使用工作项系统的命令行界面 `witadmin.exe`。`witadmin.exe` 作为 Team Explorer 的一部分安装，位于 `%Program Files%\Microsoft Visual Studio 11.0\Common7\IDE`（参见图 7-25）。

![9781430243441_Fig07-25.jpg](img/9781430243441_Fig07-25.jpg)

图 7-25.  `witadmin.exe` 命令行工具

![image](img/sq.jpg) **注意**  WIT Admin 当前不能用于托管的 TFS 服务（`tfspreview.com`）。基于云的 TFS 版本将在第 34 章中介绍。

### 更改产品待办项添加对话框

让我们从 Web 访问中的产品待办项列表开始。基于 Scrum 模板的产品的默认视图有一个快速添加对话框（参见图 7-26）。但是，如果我们的流程要求输入除标题之外的其他字段，或者我们只是想在快速添加表单中提供最常见的值，该怎么办？

![9781430243441_Fig07-26.jpg](img/9781430243441_Fig07-26.jpg)

图 7-26.  默认的 Microsoft Scrum 产品待办项添加对话框

嗯，事实证明这是可以做到的。那么，让我们将 `Effort` 字段添加到快速添加对话框中。首先，运行以下命令导出当前定义：

```
witadmin exportagileprocessconfig /p:"expense reporting" /collection:http://localhost:8080/tfs /f: exportagileprocessconfig.xml
```

然后，编辑导出的 XML 文件，将 `Effort` 字段添加到 `ProductBacklog` 部分的 `AddPanel` 块中：

```
<?xml version = "1.0" encoding = "utf-8"?>
. . .
  <ProductBacklog>
    <AddPanel>
      <Fields>
        <Field refname = "System.Title" />
        <Field refname = "Microsoft.VSTS.Scheduling.Effort" />
      </Fields>
    </AddPanel>
. . .
  </ProductBacklog>
. . .
```

保存文件，并使用反向命令导入文件：

```
witadmin importagileprocessconfig /p:"expense reporting" /collection:http://localhost:8080/tfs /f:exportagileprocessconfig.xml
```

现在 Web 访问看起来像图 7-27 所示。

![9781430243441_Fig07-27.jpg](img/9781430243441_Fig07-27.jpg)

图 7-27.  自定义后的 Microsoft Scrum 产品待办项添加对话框

### 更改产品待办项列表中的列

接下来，我们将研究在产品待办项列表中添加更多列。默认情况下，在 Microsoft Scrum 模板中，列表看起来像图 7-28。也许你想显示 `Business Value` 字段以及 `Effort` 字段。

![9781430243441_Fig07-28.jpg](img/9781430243441_Fig07-28.jpg)

图 7-28.  默认的 Microsoft Scrum 产品待办项列表

要更改列表，请使用与前一个示例相同的命令，但更改 `Columns` 部分：

```
  <ProductBacklog>
   . . .
   <Columns>
     <Column width = "400" refname = "System.Title" />
     <Column width = "100" refname = "System.State" />
     <Column width = "50" refname = "Microsoft.VSTS.Scheduling.Effort" />
     <Column width = "100" refname = "Microsoft.VSTS.Common.BusinessValue" />
     <Column width = "200" refname = "System.IterationPath" />
   </Columns>
  </ProductBacklog>
```

导入更新后的 XML 后，列表将看起来像图 7-29 所示。

![9781430243441_Fig07-29.jpg](img/9781430243441_Fig07-29.jpg)

图 7-29.  自定义后的 Microsoft Scrum 产品待办项列表

### 向面板添加状态

我们可能想要自定义的另一个区域是团队面板。如果我们已经向工作项工作流添加了更多状态，那么将其显示为面板上的附加列可能是有意义的。要添加一列，请执行以下操作：

首先，从 TFS 项目中导出公共属性：



```bash
witadmin exportcommonprocessconfig /p:"expense reporting"
/collection:http://localhost:8080/tfs /f:commonprocessconfig.xml
```

然后，通过添加 `Ready for Test` 状态来修改 XML 文件：

```xml
  <TaskWorkItems category = "Microsoft.TaskCategory">
    <States>
      <State type="Proposed" value="To Do" />
      <State type="InProgress" value="In Progress" />
      <State type="InProgress" value="Ready For Test" />
      <State type="Complete" value="Done" />
    </States>
  </TaskWorkItems>
```

最后，将更新后的 XML 文件导入回 TFS：

```bash
witadmin importcommonprocessconfig /p:"expense reporting"
/collection:http://localhost:8080/tfs /f:commonprocessconfig.xml
```

![image](img/sq.jpg) **注意** 你必须将 `Ready for Test` 状态添加到 `Microsoft.TaskCategory` 中的至少一个工作项类型中，此自定义才能生效（否则系统如何知道在 `Ready for Test` 列中显示什么内容）。

现在，如果你返回 Web Access 并刷新，看板将增加一个用于 `Ready for Test` 状态的列（参见图 7-30）。

![9781430243441_Fig07-30.jpg](img/9781430243441_Fig07-30.jpg)

图 7-30. 自定义的 Microsoft Scrum 产品团队看板

### 总结

在本章中，我们探讨了如何将 TFS 中的工作项跟踪系统用作跟踪项目中各项事务的通用工具。工作项系统是 TFS 流程映射的一部分，产品附带三个不同的模板作为起点。你可以选择直接使用这些模板，也可以根据项目需求对其进行自定义。最后，我们还了解了如何将流程中的更改同步到 Web Access 中。我们应该充分利用这些功能，为用户提供直观的系统界面。

工作项也是 TFS 中实现可追溯性的最重要部分。它们是实现我们在第 2 章中介绍的 ALM 可追溯性基石的基础。使用工作项将使我们能够实现从需求到可执行代码的全程可追溯性。

