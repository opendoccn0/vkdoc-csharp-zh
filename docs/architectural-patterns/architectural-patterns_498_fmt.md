# 混搭视图模式

混搭视图从异构数据存储（如 Hadoop、缓存和关系型数据库管理系统）中创建一个聚合的混搭视图，从而通过聚合查询结果来减少分析时间。

它通过将聚合的混搭视图存储在 HIVE 层（类似于传统数据仓库）来帮助实现更高的查询性能。对数据仓库的更新以离线批处理作业的形式进行：

| 部分支持混搭视图的（供应商）工具 | 部分数据集成混搭工具 |
| :--- | :--- |
| `IBM Netezza` <br> `Cassandra` <br> `Vertica`, `Cloudera Impala` <br> `Hortonworks Stinger` | `Damia` <br> `Yahoo Pipes` <br> `MS Popfly` <br> `Google 混搭编辑器` (`GME`) <br> `Exhibit` <br> `Apatar` <br> `MashMaker` |

表 12.2：支持混搭视图的工具与数据集成工具

您可能需要了解的混搭的一些缺点是：文本/数据不匹配、对象标识符、模式不匹配、抽象级别不匹配，以及（由于来自独立来源的数据集成导致的）较低的数据质量或准确性。