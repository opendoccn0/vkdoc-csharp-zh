# 监控现有索引向新副本的分发过程。在分发完成之前，添加的索引副本将显示为“降级”状态。在 Windows PowerShell 命令提示符下，键入以下命令：

```
Get-SPEnterpriseSearchStatus -SearchApplication $ssa -Text
```

