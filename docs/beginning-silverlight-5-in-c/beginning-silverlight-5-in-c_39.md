# DataGridTextColumn

`DataGridTextColumn` 在网格中定义了一个用于纯文本的列。这相当于 ASP.NET `DataGrid` 中的 `BoundColumn`。可为 `DataGridTextColumn` 设置的主要属性包括 `Header`（定义列标题中显示的文本）和 `DisplayMemberBinding` 属性（定义绑定到该列的数据源中的属性）。

以下示例定义了一个标题为 `Name` 的文本列，并绑定到数据源的 `Name` 属性：

```xml
<sdk:DataGrid x:Name="grid" Margin="10" AutoGenerateColumns="False">
    <sdk:DataGrid.Columns>
        <sdk:DataGridTextColumn
            Header="Name"
            Binding="{Binding Name}" />
    </sdk:DataGrid.Columns>
</sdk:DataGrid>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## DataGridCheckBoxColumn

正如你所料，`DataGridCheckBoxColumn` 包含一个复选框。如果你希望在网格中以复选框形式显示数据，这就是要使用的控件。以下是 `DataGridCheckBoxColumn` 的示例，它包含标题 `Male?` 并绑定到数据源的 `Male` 属性：

```xml
<sdk:DataGrid x:Name="grid" Margin="10" AutoGenerateColumns="False">
    <sdk:DataGrid.Columns>
        <sdk:DataGridCheckBoxColumn
            Header="Male?"
            Binding="{Binding Male}" />
    </sdk:DataGrid.Columns>
</sdk:DataGrid>
```

## DataGridTemplateColumn

如果你希望网格列中的数据既不是纯文本也不是复选框，`DataGridTemplateColumn` 提供了一种定义列内容的方式。

`DataGridTemplateColumn` 包含 `CellTemplate` 和 `CellEditingTemplate`，它们根据网格处于普通视图模式还是编辑模式来决定显示的内容。

请注意，虽然其他类型的 `DataGrid` 列具备自动排序等功能，但 `DataGridTemplateColumn` 并不具备。这些列需要添加额外的逻辑才能实现排序。

让我们考虑一个包含两个字段的示例：`FirstName` 和 `LastName`。假设在普通视图模式下，你希望数据并排显示在 `TextBlock` 控件中。然而，当用户编辑该列时，你希望显示两个 `TextBox` 控件，允许用户独立编辑 `FirstName` 和 `LastName` 列。

```xml
<sdk:DataGridTemplateColumn Header="Name">
    <sdk:DataGridTemplateColumn.CellTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBlock Padding="5,0,5,0"
                    Text="{Binding FirstName}"/>
                <TextBlock Text="{Binding LastName}"/>
            </StackPanel>
        </DataTemplate>
    </sdk:DataGridTemplateColumn.CellTemplate>
    <sdk:DataGridTemplateColumn.CellEditingTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
                <TextBox Padding="5,0,5,0"
                    Text="{Binding FirstName}"/>
                <TextBox Text="{Binding LastName}"/>
            </StackPanel>
        </DataTemplate>
    </sdk:DataGridTemplateColumn.CellEditingTemplate>
</sdk:DataGridTemplateColumn>
```

现在我们已经介绍了在 `DataGrid` 中手动定义网格的基础知识，接下来让我们尝试一下。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00196.jpeg)

## 动手实践：构建具有自定义列的 DataGrid

我认为构建一个包含扑克起手牌列表的 `DataGrid` 会很有趣。如果你曾在电视上看过扑克比赛，很可能听过玩家提到诸如“口袋火箭”和“牛仔”之类的术语。这些只是他们给起手牌起的昵称。你将在本例中构建的 `DataGrid` 将如图 5-12 所示。

**图 5-12.** 具有自定义列的 DataGrid

1. 创建一个名为 `DataGridCustomColumns` 的新 Silverlight 应用程序。允许 Visual Studio 创建一个网站项目来托管该应用程序。

2. 项目加载后，右键单击 `DataGridCustomColumns` 项目，然后选择 **添加新项**。在 **添加新项** 对话框中，选择 **代码文件** 作为模板，并将类命名为 `StartingHands.cs`，如图 5-13 所示。单击 **添加** 按钮将类添加到项目中。



[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00105.jpeg)

