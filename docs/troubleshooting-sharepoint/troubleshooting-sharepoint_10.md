# 克隆活动搜索拓扑

```
$ssa = Get-SPEnterpriseSearchServiceApplication
$active = Get-SPEnterpriseSearchTopology -SearchApplication $ssa -Active
$clone = New-SPEnterpriseSearchTopology -SearchApplication $ssa -Clone -SearchTopology $active
```

注意

请记下克隆体的 GUID。

```
# 添加新的索引组件并将其与分区关联
New-SPEnterpriseSearchIndexComponent -SearchTopology $clone -SearchServiceInstance $hostB -IndexPartition 0
```

以下是此命令的语法说明：

```
IndexComponent -SearchTopology $clone -SearchServiceInstance $ -IndexPartition 
```

`$clone` 是您正在克隆以修改克隆体的拓扑克隆。这涉及大量的克隆操作。

`$<host n>` 是 PowerShell 对象引用，指向您要添加索引副本的服务器上正在运行的搜索服务实例。它并非当前拥有索引的服务器。

`<Index partition number>` 是您要在新服务器上为其创建副本的现有索引分区的编号。大多数情况下，您可能处理的安装环境只有一个索引分区，在这种情况下，您将选择为索引分区 0 创建索引副本，并将 `"0"` 作为参数值。

您可以使用以下 PowerShell 命令来确定索引分区编号：

```
$ssa = Get-SPEnterpriseSearchServiceApplication
Get-SPEnterpriseSearchStatus -SearchApplication $ssa -Text
```

