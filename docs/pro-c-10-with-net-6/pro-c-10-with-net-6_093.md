# 第 23 章 使用 Entity Framework Core 构建数据访问层

## CarDriver 仓库接口

打开`ICarDriverRepo.cs`接口。该接口没有添加任何超出`TemporalTableBaseRepo`提供的功能。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface ICarDriverRepo : ITemporalTableBaseRepo<CarDriver>
{
}
```

## Car 仓库接口

打开`ICarRepo.cs`接口。将接口改为`public`，并按如下方式定义仓库：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface ICarRepo : ITemporalTableBaseRepo<Car>
{
    IEnumerable<Car> GetAllBy(int makeId);
    string GetPetName(int id);
}
```

## CreditRisk 接口

打开`ICreditRiskRepo.cs`接口。该接口没有添加任何超出`BaseRepo`提供的功能。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface ICreditRiskRepo : IBaseRepo<CreditRisk>
{
}
```

## CustomerOrderViewModel 仓库接口

打开`ICustomerOrderViewModelRepo.cs`接口。该接口没有添加任何超出`BaseViewRepo`提供的功能。注意它实现的是`IBaseViewRepo<T>`而不是`IBaseRepo<T>`。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface ICustomerOrderViewModelRepo : IBaseViewRepo<CustomerOrderViewModel>
{
}
```

## Customer 仓库接口

打开`ICustomerRepo.cs`接口。该接口没有添加任何超出`BaseRepo`提供的功能。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface ICustomerRepo : IBaseRepo<Customer>
{
}
```

## Driver 仓库接口

打开`IDriverRepo.cs`接口。该接口没有添加任何超出`BaseRepo`提供的功能。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface IDriverRepo : IBaseRepo<Driver>
{
}
```

## Make 仓库接口

打开`IMakeRepo.cs`接口。该接口没有添加任何超出`TemporalTableBaseRepo`提供的功能。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface IMakeRepo : ITemporalTableBaseRepo<Make>
{
}
```

## Order 仓库接口

打开`IOrderRepo.cs`接口。该接口没有添加任何超出`TemporalTableBaseRepo`提供的功能。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface IOrderRepo : IBaseRepo<Order>
{
}
```

## Radio 仓库接口

打开`IRadioRepo.cs`接口。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Interfaces;

public interface IRadioRepo : ITemporalTableBaseRepo<Radio>
{
}
```

至此，特定于实体的仓库接口已完成。

