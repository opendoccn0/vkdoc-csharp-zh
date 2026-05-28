# 实现特定于实体的仓库

实现的仓库大部分功能继承自基类。本节涵盖从基仓库添加或重写的功能。在`AutoLot.Dal`项目的`Repos`目录中，添加以下仓库类：

- `CarDriverRepo.cs`
- `CarRepo.cs`
- `CreditRiskRepo.cs`
- `CustomerOrderViewModelRepo.cs`
- `CustomerRepo.cs`
- `DriverRepo.cs`
- `MakeRepo.cs`
- `OrderRepo.cs`

接下来的章节将完成这些仓库。

> **注意**：你会注意到没有一个仓库类包含错误处理或日志记录代码。这是有意为之，以保持示例的专注性。在生产代码中，你需要确保处理（并记录）错误。