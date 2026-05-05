# 在所有要为其现有索引分区添加索引副本的服务器上启动搜索服务实例

```
$HostB = Get-SPEnterpriseSearchServiceInstance -Identity "Server2"
Start-SPEnterpriseSearchServiceInstance -Identity $HostB
```

