# SetNull

将外键属性设置为 null。

## Restrict

无。

## 必需关系

必需关系是指依赖实体*不能*将外键值设置为 null 的关系。对于必需关系，默认行为是 `Cascade`。表 21-6 展示了依赖实体的级联行为以及在使用 SQL Server 时对数据库记录的影响。

***表 21-6.** 必需关系的级联行为*

| **删除行为** | **对依赖项的影响（内存中）** | **对依赖项的影响（数据库中）** |
| --- | --- | --- |
| `Cascade`（默认） | 实体被删除。 | 实体被删除。 |
| `ClientCascade` | 实体被删除。 | 对于不支持级联删除的数据库，EF Core 会删除这些实体。 |
| `ClientSetNull` | `SaveChanges` 抛出异常。 | 无。 |
| `SetNull` | `SaveChanges` 抛出异常。 | `SaveChanges` 抛出异常。 |
| `Restrict` | 无。 | 无。 |

