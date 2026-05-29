# 10. 表单与验证

设计汽车服务中心应用程序的主要业务动机是通过透明且高效的自动化系统来推动汽车维修业务，该系统将为客户和维修工程师提供无缝沟通。客户应该能够联系维修工程师提出服务请求，而维修工程师则应及时向客户回复服务进度的具体细节。为了建立上述业务与客户之间的沟通渠道，我们需要设计数据输入屏幕，这些屏幕传统上被称为表单。

在本章中，我们将为新的服务请求定义一个工作流，该请求由客户创建，由管理员监控，并由维修工程师组织。我们将创建一个服务请求表单，供客户用来发起新的服务请求。还将创建一个通用视图来显示关联的服务请求列表，该视图将根据用户角色显示所有服务请求。

我们将创建一个服务请求详情视图，帮助客户、维修工程师和管理员查看正在进行或已完成服务的详细信息。客户和维修工程师可以使用服务请求详情视图发送和接收消息，从而共享有关正在进行汽车维修的信息和细节。

我们还将通过 ASP.NET Core 的 `DataAnnotation` 特性来关注用户输入验证。在需要自定义验证的地方，我们将通过实现 `ValidationAttribute` 和 `IClientModelValidator` 来开发自定义验证特性。客户端自定义验证将通过创建非侵入式 JQuery 适配器并将自定义验证函数附加到 JQuery 验证器框架来实现。

最后，我们将为汽车服务中心应用程序实现国际化，以支持不同的文化和语言。

## 服务请求工作流

在本节中，我们将为汽车服务中心应用程序定义一个自定义工作流，通过该工作流，我们可以确保客户和维修工程师之间最高水平的透明度和良好沟通。

当客户为其汽车提交新的服务请求时，该工作流将被触发。该请求以“新建”状态进入管理员队列。然后，管理员审查该请求，并决定将其分配给可用的维修工程师（通过将请求状态标记为“已启动”），或与客户沟通以获取更多信息（根据信息，请求状态将为“待处理”或“已拒绝”）。维修工程师负责维修并继续操作，此时服务请求状态将为“进行中”。服务完成后，维修工程师会将状态切换为“待客户批准”。在此阶段，客户可以查看其汽车和服务请求详情，如果他对服务质量满意，可以将状态标记为“已完成”，否则他可以将状态更新为“请求信息”。管理员将监控其服务请求队列中标记为“请求信息”的服务，并适当地与客户联系以解决任何待处理事项。

汽车服务中心服务请求工作流如图 10-1 所示。

![A448765_1_En_10_Fig1_HTML.gif](img/A448765_1_En_10_Fig1_HTML.gif)

图 10-1.

汽车服务中心应用程序的服务请求工作流

## 服务请求表单

在本节中，我们将创建一个服务请求表单，客户可以通过该表单提交新的服务请求。服务工程师和管理员也可以创建服务请求，因为有些客户可能会直接前往服务站请求新的服务。

注意

在本书的范围内，我们将实现一个简单的服务请求表单，但在实际应用中，服务请求表单可能复杂且庞大。

我们将从在 `ASC.Models` 项目中创建一个实体模型开始，如清单 10-1 所示。`ServiceRequest` 实体包含的属性用于捕获车辆名称、车辆类型、状态、客户请求的服务、负责提供服务的服务工程师、请求日期和完成日期等信息。`ServiceRequest` 实体的 `RowKey` 将是一个唯一的 `Guid` 值，而 `PartitionKey` 将是请求服务的客户的电子邮件地址。

```
using ASC.Models.BaseTypes;
using System;
namespace ASC.Models.Models
{
public class ServiceRequest : BaseEntity, IAuditTracker
{
public ServiceRequest() { }
public ServiceRequest(string email)
{
this.RowKey = Guid.NewGuid().ToString();
this.PartitionKey = email;
}
public string VehicleName { get; set; }
public string VehicleType { get; set; }
public string Status { get; set; }
public string RequestedServices { get; set; }
public DateTime? RequestedDate { get; set; }
public DateTime? CompletedDate { get; set; }
public string ServiceEngineer { get; set; }
}
}
清单 10-1.
ServiceRequest 实体
```

现在，我们将在 `ASC.Business` 项目的 `Interfaces` 文件夹下创建 `IServiceRequestOperations` 接口，如清单 10-2 所示。该接口将包含所有用于在 Azure 表存储中插入和更新服务请求详细信息的关键方法。

```
using ASC.Models.Models;
using System.Threading.Tasks;
namespace ASC.Business.Interfaces
{
public interface IServiceRequestOperations
{
Task CreateServiceRequestAsync(ServiceRequest request);
Task UpdateServiceRequestAsync(ServiceRequest request);
Task UpdateServiceRequestStatusAsync(string rowKey, string partitionKey, string status);
}
}
清单 10-2.
IServiceRequestOperations 接口
```

创建一个名为 `ServiceRequestOperations` 的类，该类将实现 `IServiceRequestOperations`，如清单 10-3 所示。`CreateServiceRequestAsync` 方法将在 Azure 表存储中创建一个新的服务请求。`UpdateServiceRequestAsync` 将更新 Azure 表存储中的服务请求详细信息。`UpdateServiceRequestStatusAsync` 方法将使用 `status` 参数中传递的值更新服务请求的状态。

```
using ASC.Business.Interfaces;
using ASC.DataAccess.Interfaces;
using ASC.Models.Models;
using System;
using System.Threading.Tasks;

namespace ASC.Business
{
    public class ServiceRequestOperations : IServiceRequestOperations
    {
        private readonly IUnitOfWork _unitOfWork;

        public ServiceRequestOperations(IUnitOfWork unitOfWork)
        {
            _unitOfWork = unitOfWork;
        }

        public async Task CreateServiceRequestAsync(ServiceRequest request)
        {
            using (_unitOfWork)
            {
                await _unitOfWork.Repository().AddAsync(request);
                _unitOfWork.CommitTransaction();
            }
        }

        public async Task UpdateServiceRequestAsync(ServiceRequest request)
        {
            using (_unitOfWork)
            {
                await _unitOfWork.Repository().UpdateAsync(request);
                _unitOfWork.CommitTransaction();
                return request;
            }
        }

        public async Task UpdateServiceRequestStatusAsync(string rowKey, string partitionKey, string status)
        {
            using (_unitOfWork)
            {
                var serviceRequest = await _unitOfWork.Repository().FindAsync(partitionKey, rowKey);
                if (serviceRequest == null)
                    throw new NullReferenceException();

                serviceRequest.Status = status;
                await _unitOfWork.Repository().UpdateAsync(serviceRequest);
                _unitOfWork.CommitTransaction();
                return serviceRequest;
            }
        }
    }
}
```

清单 10-3. `ServiceRequestOperations` 类

在 `ASC.Web` 项目的 `Startup` 类的 `ConfigureServices` 方法中解析 `IServiceRequestOperations` 的依赖关系，如清单 10-4 所示。

```
services.AddScoped<IServiceRequestOperations, ServiceRequestOperations>();
```

清单 10-4. 解析 `IServiceRequestOperations` 的依赖关系

为了支持控制器操作和视图，我们将在 `ServiceRequests` 区域的 `Models` 文件夹下创建一个名为 `NewServiceRequestViewModel` 的类，如清单 10-5 所示。这是我们将在创建新服务请求时使用的视图模型。`Required` 属性使该属性在模型中成为必填项，`Display` 属性用于为属性指定一个可用于显示目的的名称。

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ASC.Web.Areas.ServiceRequests.Models
{
    public class NewServiceRequestViewModel
    {
        [Required]
        [Display(Name ="Vehicle Name")]
        public string VehicleName { get; set; }

        [Required]
        [Display(Name = "Vehicle Type")]
        public string VehicleType { get; set; }

        [Required]
        [Display(Name = "Requested Services")]
        public string RequestedServices { get; set; }

        [Required]
        [Display(Name = "Requested Date")]
        public DateTime? RequestedDate { get; set; }
    }
}
```

清单 10-5. `NewServiceRequestViewModel` 类

在 `ServiceRequests` 区域的 `Models` 文件夹下创建一个名为 `ServiceRequestMappingProfile` 的类，如清单 10-6 所示。`ServiceRequestMappingProfile` 将用于创建 `ServiceRequest` Azure 表存储实体与 `NewServiceRequestViewModel` 之间的 AutoMapper 映射，这在业务模型与视图模型之间的相互转换中非常有用。

```
using ASC.Models.Models;
using AutoMapper;

namespace ASC.Web.Areas.ServiceRequests.Models
{
    public class ServiceRequestMappingProfile : Profile
    {
        public ServiceRequestMappingProfile()
        {
            CreateMap<ServiceRequest, NewServiceRequestViewModel>();
            CreateMap<NewServiceRequestViewModel, ServiceRequest>();
        }
    }
}
```

清单 10-6. `ServiceRequestMappingProfile` 类中的 AutoMapper 映射

现在，我们将在 `ASC.Models` 项目的 `Constants` 文件中创建两个枚举类型——`MasterKeys` 和 `Status`，如清单 10-7 所示。这些枚举有助于在项目中引用主数据键，而不是硬编码主数据字符串。`Status` 枚举用于引用服务请求的状态。`VehicleName` 和 `VehicleType` 键用于检索与车辆相关的主数据。

```
public enum MasterKeys
{
    VehicleName, VehicleType
}

public enum Status
{
    New, Denied, Pending, Initiated, InProgress, PendingCustomerApproval,
    RequestForInformation, Completed
}
```

清单 10-7. 枚举类型

在 `ServiceRequests` 区域下创建一个名为 `ServiceRequestController` 的新控制器，如清单 10-8 所示。`ServiceRequestController` 构造函数接受 `IServiceRequestOperations`、`IMapper` 和 `IMasterDataCacheOperations` 依赖项，这些依赖项在控制器操作中使用。

`ServiceRequestController` 有两个操作，一个用于 GET 操作，另一个用于 POST 操作。GET 操作用于呈现用于创建新服务请求的 `ServiceRequest` 视图。在 GET 操作中，我们从 Redis 缓存中获取所需的主数据，并将其保存在 `ViewBag` 字典中。这些主数据信息用于填充视图上的选择选项。

在 `ModelState` 有效时，POST 操作会将新的服务请求保存到 Azure 表存储，并在成功保存操作后将用户重定向到仪表板。

> **注意**
> 使用我们在第 7 章中开发的主数据管理屏幕来设置车辆名称、车辆类型和状态的参考数据。

```
using Microsoft.AspNetCore.Mvc;
using ASC.Web.Controllers;
using ASC.Business.Interfaces;
using ASC.Models.Models;
using ASC.Utilities;
using System;
using System.Threading.Tasks;
using ASC.Web.Areas.ServiceRequests.Models;
using AutoMapper;
using ASC.Web.Data;
using System.Linq;
using ASC.Models.BaseTypes;

namespace ASC.Web.Areas.ServiceRequests.Controllers
{
    [Area("ServiceRequests")]
    public class ServiceRequestController : BaseController
    {
        private readonly IServiceRequestOperations _serviceRequestOperations;
        private readonly IMapper _mapper;
        private readonly IMasterDataCacheOperations _masterData;

        public ServiceRequestController(IServiceRequestOperations operations, IMapper mapper, IMasterDataCacheOperations masterData)
        {
            _serviceRequestOperations = operations;
            _mapper = mapper;
            _masterData = masterData;
        }

        [HttpGet]
        public async Task ServiceRequest()
        {
            var masterData = await _masterData.GetMasterDataCacheAsync();
            ViewBag.VehicleTypes = masterData.Values.Where(p => p.PartitionKey == MasterKeys.VehicleType.ToString()).ToList();
            ViewBag.VehicleNames = masterData.Values.Where(p => p.PartitionKey == MasterKeys.VehicleName.ToString()).ToList();
            return View(new NewServiceRequestViewModel());
        }

        [HttpPost]
        public async Task ServiceRequest(NewServiceRequestViewModel request)
        {
            if (!ModelState.IsValid)
            {
                var masterData = await _masterData.GetMasterDataCacheAsync();
                ViewBag.VehicleTypes = masterData.Values.Where(p => p.PartitionKey == MasterKeys.VehicleType.ToString()).ToList();
                ViewBag.VehicleNames = masterData.Values.Where(p => p.PartitionKey == MasterKeys.VehicleName.ToString()).ToList();
                return View(request);
            }

            // 将视图模型映射到 Azure 模型
            var serviceRequest = _mapper.Map(request);

            // 设置 RowKey、PartitionKey、RequestedDate、Status 属性
            serviceRequest.PartitionKey = HttpContext.User.GetCurrentUserDetails().Email;
            serviceRequest.RowKey = Guid.NewGuid().ToString();
            serviceRequest.RequestedDate = request.RequestedDate;
            serviceRequest.Status = Status.New.ToString();

            await _serviceRequestOperations.CreateServiceRequestAsync(serviceRequest);
            return RedirectToAction("Dashboard", "Dashboard", new { Area = "ServiceRequests" });
        }
    }
}
```

清单 10-8. `ServiceRequestController` 类

服务请求的 cshtml 视图如清单 10-9 所示。这是一个简单的视图，其中包含两个用于选择车辆类型和名称的下拉选项、一个用于输入请求服务的文本区域，以及一个用于选择请求日期的日期选择器。使用 JQuery 代码来初始化日期选择器和带有 Material Design 风格的选择控件。

```
@model ASC.Web.Areas.ServiceRequests.Models.NewServiceRequestViewModel
@using System.Globalization
@{
    Layout = "_SecureLayout";
}

@* 详细信息部分 *@

新建服务请求

请选择一个选项

请选择一个选项

创建
发送

@section Scripts{

    $(document).ready(function () {
        $('.datepicker').pickadate({
            selectMonths: true,
            selectYears: 15
        });
        $('select').material_select();
        $("select[required]").css({ display: "block", position: 'absolute', visibility: 'hidden' });
    });

}
```

清单 10-9. 新建服务请求视图

注意

我们需要以下代码来对选择列表调用必填验证。这是针对 Material 选择列表的一个已知变通方法。

```
$("select[required]").css({ display: "block", position: 'absolute', visibility: 'hidden' });
```

另一个需要记住的重要点是使用 `data-value` 属性，这对于 Materialize 日期选择器在页面加载时填充日期是必需的。在清单 10-9 中，我们使用 `'dd MMM, yyyy'` 格式来格式化日期，以保持与默认的 Materialize 日期格式同步。

为了提供对服务请求屏幕的导航，我们需要更新 `Navigation.json` 文件，如清单 10-10 所示，以在左侧导航中反映新的菜单项。

```
{
    "DisplayName": "服务请求",
    "MaterialIcon": "local_laundry_service",
    "Link": "",
    "IsNested": true,
    "Sequence": 3,
    "UserRoles": [ "User", "Engineer", "Admin" ],
    "NestedItems": [
        {
            "DisplayName": "新建服务请求",
            "MaterialIcon": "insert_invitation",
            "Link": "/ServiceRequests/ServiceRequest/ServiceRequest",
            "IsNested": false,
            "Sequence": 1,
            "UserRoles": [ "User", "Engineer", "Admin" ],
            "NestedItems": []
        }
    ]
},
```

清单 10-10. 更新后的 `Navigation.json` 文件，包含服务请求视图

运行应用程序并以任意用户身份登录，我们应该会看到如图 10-2 所示的左侧菜单项。

![A448765_1_En_10_Fig2_HTML.jpg](img/A448765_1_En_10_Fig2_HTML.jpg)

图 10-2. 新建服务请求左侧导航菜单选项

通过点击左侧导航菜单项导航到新建服务请求屏幕。新建服务请求屏幕将如图 10-3 所示显示。

![A448765_1_En_10_Fig3_HTML.jpg](img/A448765_1_En_10_Fig3_HTML.jpg)

图 10-3. 新建服务请求屏幕

如果我们不输入任何值并点击创建，将会显示验证错误消息，如图 10-4 所示。

![A448765_1_En_10_Fig4_HTML.jpg](img/A448765_1_En_10_Fig4_HTML.jpg)

图 10-4.

服务请求屏幕上的验证消息

输入信息并点击创建按钮。一个新的服务请求将在`ServiceRequest` Azure 表存储中创建，如图 10-5 所示，并且用户将被重定向回仪表板。

![A448765_1_En_10_Fig5_HTML.jpg](img/A448765_1_En_10_Fig5_HTML.jpg)

图 10-5. 在 Azure 表存储中创建的新服务请求

## 仪表盘视图

在上一节中，我们创建了一个主要用于客户提交新服务请求的“新建服务请求”表单。在本节中，我们将为所有用户角色构建仪表盘视图。仪表盘视图的主要目标如下。

1.  对于客户
    1.  应提供其过去一年内自己的服务请求列表，按从最新到最旧的顺序排序。

2.  对于服务工程师
    1.  应提供过去 7 天内与其关联的、状态为“新建”、“已启动”、“进行中”和“请求信息”的进行中服务请求列表，并按请求日期降序排序。
    2.  还应提供与其关联的服务请求的最新 20 条服务更新。

3.  对于管理员
    1.  应提供上周内状态为“新建”、“已启动”、“进行中”和“请求信息”的进行中服务请求列表，并按请求日期降序排序。
    2.  还应提供所有服务请求的最新 20 条更新。
    3.  应提供关于服务工程师与其关联的进行中服务请求的统计数据。

作为从基于 Azure 表存储的服务请求中根据不同用户角色和状态的不同筛选条件获取相关信息的第一步，我们应该扩展 `IRepository` 及其实现，以支持多条件查询执行。扩展 `IRepository` 类，添加 `FindAllByQuery` 方法，如代码清单 10-11 所示。

```
Task<IEnumerable> FindAllByQuery(string query);
```

代码清单 10-11. `IRepository` 接口中的 `FindAllByQuery` 方法

在 `Repository` 类中实现 `FindAllByQuery` 方法，如代码清单 10-12 所示。`FindAllByQuery` 方法接受一个字符串类型的查询参数。该查询被传递给 `ExecuteQuerySegmentedAsync` 方法，最终将结果返回给调用方法。

```
public async Task<IEnumerable> FindAllByQuery(string query)
{
    TableContinuationToken tableContinuationToken = null;
    var result = await storageTable.ExecuteQuerySegmentedAsync(new TableQuery().Where(query), tableContinuationToken);
    return result.Results as IEnumerable;
}
```

代码清单 10-12. `FindAllByQuery` 方法

在开始生成查询之前，在 `ASC.Models` 项目的 `Constants` 静态类中添加以下常量值，如代码清单 10-13 所示。这些常量值有助于为 Azure 表存储创建 where 子句条件。

```
public static class Constants
{
    public const string Equal = "eq";
    public const string NotEqual = "ne";
    public const string GreaterThan = "gt";
    public const string GreaterThanOrEqual = "ge";
    public const string LessThan = "lt";
    public const string LessThanOrEqual = "le";
}
```

代码清单 10-13. `Constants` 类

现在我们需要创建不同的查询，这些查询可以传递给 `FindAllByQuery` 仓库方法。在 `ASC.Models` 项目中创建一个名为 `Queries` 的文件夹。在 `Queries` 文件夹内创建一个名为 `Queries` 的静态类，并向其中添加 `GetDashboardQuery` 方法，该方法将创建必要的查询以检索仪表盘数据，如代码清单 10-14 所示。仪表盘查询首先包含服务请求日期子句，然后检查状态、用户电子邮件和服务工程师电子邮件等可选参数。用户电子邮件和服务工程师电子邮件子句用于检索仅与他们关联的服务请求。示例查询如下所示。

```
(RequestedDate ge datetime‘2016-06-24T03:39:09.4174760Z’) and (Email eq ‘intstrings@gmail.com’) and (Status eq ‘New’or Status eq 'InProgress’or Status eq ‘Initiated’or Status eq ‘RequestForInformation’)
```

```
using ASC.Models.BaseTypes;
using Microsoft.WindowsAzure.Storage.Table;
using System;
using System.Collections.Generic;
namespace ASC.Models.Queries
{
    public class Queries
    {
        public static string GetDashboardQuery(DateTime? requestedDate,
            List<string> status = null,
            string email = "",
            string serviceEngineerEmail = "")
        {
            var finalQuery = string.Empty;
            var statusQueries = new List<string>();
            // 添加请求日期子句
            if (requestedDate.HasValue)
            {
                finalQuery = TableQuery.GenerateFilterConditionForDate("RequestedDate", Constants.GreaterThanOrEqual, requestedDate.Value);
            }
            // 如果传入了电子邮件参数，则添加电子邮件子句
            if (!string.IsNullOrWhiteSpace(email))
            {
                finalQuery = !string.IsNullOrWhiteSpace(finalQuery) ?
                    TableQuery.CombineFilters(finalQuery, TableOperators.And, TableQuery.GenerateFilterCondition("PartitionKey", Constants.Equal, email)) :
                    TableQuery.GenerateFilterCondition("PartitionKey", Constants.Equal, email);
            }
            // 如果传入了服务工程师电子邮件参数，则添加服务工程师电子邮件子句
            if (!string.IsNullOrWhiteSpace(serviceEngineerEmail))
            {
                finalQuery = !string.IsNullOrWhiteSpace(finalQuery) ?
                    TableQuery.CombineFilters(finalQuery, TableOperators.And, TableQuery.GenerateFilterCondition("ServiceEngineer", Constants.Equal, serviceEngineerEmail)) :
                    TableQuery.GenerateFilterCondition("ServiceEngineer", Constants.Equal, serviceEngineerEmail);
            }
            // 如果传入了状态参数，则添加状态子句。
            // 各个状态子句使用 OR 条件连接
            if (status != null)
            {
                foreach (var state in status)
                {
                    statusQueries.Add(TableQuery.GenerateFilterCondition("Status", Constants.Equal, state));
                }
                var statusQuery = string.Join(string.Format("{0} ", TableOperators.Or), statusQueries);
                finalQuery = !string.IsNullOrWhiteSpace(finalQuery) ?
                    string.Format("{0} {1} ({2})", finalQuery, TableOperators.And, statusQuery) :
                    string.Format("({0})", statusQuery);
            }
            return finalQuery;
        }
    }
}
```

代码清单 10-14. `Queries` 类中的 `GetDashboardQuery` 方法

我们将在 `IServiceRequestOperations` 中添加 `GetServiceRequestsByRequestedDateAndStatus` 方法，如代码清单 10-15 所示。

```
Task<List<ServiceRequest>> GetServiceRequestsByRequestedDateAndStatus(DateTime? requestedDate,
    List<string> status = null,
    string email = "",
    string serviceEngineerEmail = "");
```

代码清单 10-15. `IServiceRequestOperations` 接口中的 `GetServiceRequestsByRequestedDateAndStatus` 方法

`GetServiceRequestsByRequestedDateAndStatus` 方法的实现如代码清单 10-16 所示。此方法将请求日期作为必需参数，将状态、电子邮件、服务工程师电子邮件作为可选参数，然后调用 `Queries` 类的 `GetDashboardQuery` 方法以获取构建好的查询，并将其传递给 `IRepository<ServiceRequest>` 的 `FindAllByQuery` 方法。查询执行的结果将返回给调用者。

```
public async Task<List<ServiceRequest>> GetServiceRequestsByRequestedDateAndStatus(DateTime? requestedDate,
    List<string> status = null,
    string email = "",
    string serviceEngineerEmail = "")
{
    var query = Queries.GetDashboardQuery(requestedDate, status, email, serviceEngineerEmail);
    var serviceRequests = await _unitOfWork.Repository<ServiceRequest>().FindAllByQuery(query);
    return serviceRequests.ToList();
}
```

代码清单 10-16. `GetServiceRequestsByRequestedDateAndStatus` 方法

现在后端查询逻辑已经准备就绪，我们将开始在 `ASC.Web` 项目中进行前端实现。在 `ServiceRequests` 区域的 `Models` 文件夹下创建一个 `DashboardViewModel`，如代码清单 10-17 所示。仪表盘视图模型将包含在仪表盘上显示数据所需的所有必要属性，例如 `ServiceRequests` 用于根据用户角色和状态显示最近的服务请求。

```
using ASC.Models.Models;
using System.Collections.Generic;
namespace ASC.Web.Areas.ServiceRequests.Models
{
    public class DashboardViewModel
    {
        public List<ServiceRequest> ServiceRequests { get; set; }
    }
}
```

代码清单 10-17. `DashboardViewModel` 类

现有来自 Dashboard 控制器的 Dashboard 操作代码已按清单 10-18 所示进行了修改。`ServiceRequestOperations` 和 `MasterDataCacheOperations` 依赖项被注入到 Dashboard 控制器的构造函数中。Dashboard 操作将根据用户角色，使用适当的参数调用 `GetServiceRequestsByRequestedDateAndStatus` 方法。返回的结果被映射到 `DashboardViewModel` 的 `ServiceRequests` 属性，并返回给视图。

```csharp
private readonly IServiceRequestOperations _serviceRequestOperations;
private readonly IMasterDataCacheOperations _masterData;
public DashboardController(IServiceRequestOperations operations, IMasterDataCacheOperations masterData)
{
    _serviceRequestOperations = operations;
    _masterData = masterData;
}
public async Task Dashboard()
{
    // 要查询的状态列表。
    var status = new List<string>
    {
        Status.New.ToString(),
        Status.InProgress.ToString(),
        Status.Initiated.ToString(),
        Status.RequestForInformation.ToString()
    };
    List<ServiceRequest> serviceRequests = new List<ServiceRequest>();
    if (HttpContext.User.IsInRole(Roles.Admin.ToString()))
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddDays(-7),
            status);
    }
    else if (HttpContext.User.IsInRole(Roles.Engineer.ToString()))
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddDays(-7),
            status,
            serviceEngineerEmail: HttpContext.User.GetCurrentUserDetails().Email);
    }
    else
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddYears(-1),
            email: HttpContext.User.GetCurrentUserDetails().Email);
    }
    return View(new DashboardViewModel { ServiceRequests = serviceRequests.OrderByDescending(p => p.RequestedDate).ToList()});
}
```

清单 10-18. 更新后的 Dashboard 操作

**注意**

目前我们正在构建通用的仪表板功能，以根据用户角色显示服务请求。面向管理员和服务工程师角色的额外仪表板功能将在本章后续部分开发。

下一步是修改 `Dashboard.cshtml` 以反映服务请求表格。仪表板视图主要包含一个表格，该表格通过 `DashboardViewModel` 的 `ServiceRequests` 属性填充。此表格使用 JQuery DataTable 进行初始化，以便我们获得默认的分页、排序和筛选功能。

服务请求表格的列填充了客户电子邮件、服务请求状态、服务请求日期、处理该服务的服务工程师的电子邮件。状态列使用颜色编码来区分服务请求的状态。在最后一列，我们有一个查看图标，可用于导航到相应的服务详情页面。

为了获得可重用的视图，我们将为服务请求 DataTable 创建一个分部视图。在 ServiceRequests 区域的 `Views/Shared` 文件夹（在 ServiceRequests 区域的 Views 文件夹下创建一个名为 Shared 的新文件夹）中创建一个名为 `_ServiceRequestGrid.cshtml` 的视图，如清单 10-19 所示。此分部视图将 `ServiceRequest` 列表作为模型，并迭代每个项目以表格格式呈现。区块名称和表格的 Id 从 Dashboard 页面传递，以唯一标识同一仪表板视图上的区块。`_ServiceRequestGrid` 还使用 `ViewBag` 中的一个参数来检查分部视图是否为审计模式渲染，如果是审计模式，则会向最终用户显示一个额外的“请求的服务”列以及其他列。如果“请求的服务”属性的内容长度超过 50 个字符，则显示前 50 个字符的截断文本，否则显示完整文本。

```html
@model IEnumerable<ServiceRequest>
@using ASC.Models.BaseTypes
@{
    var isAudit = ViewBag.IsAudit;
}

<h3>@ViewBag.SectionName</h3>

@* 显示服务请求列表 *@
<table class="table table-striped table-condensed table-hover">
    <thead>
        <tr>
            <th data-field="RowKey" data-sortable="true">RowKey</th>
            <th data-field="PartitionKey" data-sortable="true">PartitionKey</th>
            <th data-field="User" data-sortable="true">用户</th>
            <th data-field="Status" data-sortable="true">状态</th>
            <th data-field="RequestedDate" data-sortable="true">请求日期</th>
            <th data-field="ServiceEngineer" data-sortable="true">服务工程师</th>
            @if (isAudit)
            {
                <th data-field="RequestedServices" data-sortable="true">请求的服务</th>
            }
            <th>查看</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var serviceRequest in Model)
        {
            <tr>
                <td>@serviceRequest.RowKey</td>
                <td>@serviceRequest.PartitionKey</td>
                <td>
                    @(!serviceRequest.PartitionKey.Contains('-') ?
                        serviceRequest.PartitionKey :
                        serviceRequest.PartitionKey.Split(new char[] { '-' })[0])
                </td>
                <td>
                    @switch ((Status)Enum.Parse(typeof(Status), serviceRequest.Status))
                    {
                        case Status.New:
                        case Status.Initiated:
                        case Status.InProgress:
                        case Status.Completed:
                            <span class="label label-primary">
                                @serviceRequest.Status
                            </span>
                            break;
                        case Status.RequestForInformation:
                        case Status.Pending:
                        case Status.Denied:
                            <span class="label label-warning">
                                @serviceRequest.Status
                            </span>
                            break;
                        case Status.PendingCustomerApproval:
                            <span class="label label-danger">
                                @serviceRequest.Status
                            </span>
                            break;
                        default:
                            break;
                    }
                </td>
                <td>
                    @(serviceRequest.RequestedDate == null ? "" : serviceRequest.RequestedDate.Value.ToString("dd/MM/yyyy") )
                </td>
                <td>@serviceRequest.ServiceEngineer</td>
                @if (isAudit)
                {
                    var trimText = String.IsNullOrWhiteSpace(serviceRequest.RequestedServices) ?
                        string.Empty :
                        serviceRequest.RequestedServices.Length > 50 ?
                        string.Format("{0}...",serviceRequest.RequestedServices.Substring(0, 50)) :
                        serviceRequest.RequestedServices;
                    <td>@trimText</td>
                }
                <td>
                    <a href="/ServiceRequests/View/@serviceRequest.RowKey">
                        <span class="glyphicon glyphicon-eye-open"></span>
                    </a>
                </td>
            </tr>
        }
    </tbody>
</table>
```

清单 10-19. 服务请求列表分部视图

按清单 10-20 所示更新 Dashboard 视图。在视图中，我们调用 `_ServiceRequestGrid` 分部视图，并从模型传递 `ServiceRequests` 属性。我们还传递 `"Service Requests"` 作为区块名称，`"tblServiceRequests"` 作为 Id，以及 `false` 作为 `IsAudit`。在 JQuery 代码中，我们使用 DataTable 初始化 `tblServiceRequests`，并使用 Material Design 初始化所有 select 标签。

```
@model ASC.Web.Areas.ServiceRequests.Models.DashboardViewModel
@using ASC.Models.BaseTypes
@{
Layout = "_SecureLayout";
}

@await Html.PartialAsync("_ServiceRequestGrid", Model.ServiceRequests, new ViewDataDictionary(ViewData) {
{ "SectionName", "Service Requests" },
{ "Id", "tblServiceRequests" },
{ "IsAudit", false }
})
@section Scripts{

$(document).ready(function () {
// 初始化 DataTable 以显示服务请求列表
var table = $('#tblServiceRequests').DataTable({
'pageLength': 3,
// 每页显示的记录数
'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, 'All']],
// 移除默认排序
'sorting': [],
'columns': [{ "visible": false }, { "visible": false }, null, { "width": "20%" }, null, null, null]
});
// 设置 DataTable 和“每页显示记录数”下拉菜单的样式
$('.tblServiceRequests').css("width", "100%");
$('select[name$="ServiceRequests_length"]').material_select();
});

}
```

清单 10-20. Dashboard 视图

运行应用程序，如果管理员登录应用程序，他应该能看到过去 7 天的服务请求，如图 10-6 所示。

![A448765_1_En_10_Fig6_HTML.jpg](img/A448765_1_En_10_Fig6_HTML.jpg)

图 10-6. 管理员登录后的仪表板视图

如果客户登录系统，他应该能看到自己的服务请求，如图 10-7 所示。

![A448765_1_En_10_Fig7_HTML.jpg](img/A448765_1_En_10_Fig7_HTML.jpg)

图 10-7. 客户登录后的仪表板视图

如果服务工程师登录系统，他应该能看到过去 7 天内与他关联的服务请求。由于没有与服务工程师关联的服务请求，因此不会显示任何记录，如图 10-8 所示。

![A448765_1_En_10_Fig8_HTML.jpg](img/A448765_1_En_10_Fig8_HTML.jpg)

图 10-8. 服务工程师的仪表板视图（无记录）

现在，我们将为管理员和服务工程师角色扩展仪表板，以显示服务请求的前 20 条最新更新。随着时间的推移，任何给定的服务请求都可能更改以下属性。

1. 请求的服务
2. 状态
3. 服务工程师

由于我们已经在 `ServiceRequestAudit` 表中捕获了所有这些信息，因此我们需要首先查询此表，以获取按时间顺序更改的前 20 个服务请求。

我们将从扩展 `IRepository` 开始，使其公开一个查询 Audit 表的方法，如清单 10-21 所示。

```
Task> FindAllInAuditByQuery(string query);
```

清单 10-21. `FindAllInAuditByQuery` 方法

在 Repository 类上实现 `FindAllInAuditByQuery` 方法，如清单 10-22 所示。`FindAllInAuditByQuery` 方法首先获取 audit CloudTable 的实例，然后通过将结果限制为前 20 条来执行查询（该查询作为参数传递给方法）。最后，它将结果返回给调用方法。

```
public async Task> FindAllInAuditByQuery(string query)
{
var auditTable = tableClient.GetTableReference($"{typeof(T).Name}Audit");
TableContinuationToken tableContinuationToken = null;
var result = await auditTable.ExecuteQuerySegmentedAsync(new TableQuery().Take(20).Where(query), tableContinuationToken);
return result.Results as IEnumerable;
}
```

清单 10-22. `FindAllInAuditByQuery` 方法

为了从 Audit 表中获取结果，我们将创建一个方法，该方法返回与 Dashboard 查询类似的查询。在 ASC.Models 项目的 Queries 类中创建一个 `GetDashboardAuditQuery` 方法，如清单 10-23 所示。如果传入了服务工程师的电子邮件，此方法将基于电子邮件创建一个 where 子句，否则返回空字符串。

```
public static string GetDashboardAuditQuery(string email = "")
{
var finalQuery = string.Empty;
// 如果电子邮件作为参数传入，则添加电子邮件子句
if (!string.IsNullOrWhiteSpace(email))
{
finalQuery =  TableQuery.GenerateFilterCondition("ServiceEngineer", Constants.Equal, email);
}
return finalQuery;
}
```

清单 10-23. Queries 类中的 `GetDashboardAuditQuery` 方法

在 `IServiceRequestOperations` 接口中创建 `GetServiceRequestsFromAudit` 方法，如清单 10-24 所示，该方法将作为一个业务方法来检索服务请求审计信息。

```
Task> GetServiceRequestsFormAudit(string serviceEngineerEmail = "");
```

清单 10-24. `IServiceRequestOperations` 接口中的 `GetServiceRequestsFormAudit` 方法

我们需要在 `ServiceRequestOperations` 中实现 `GetServiceRequestsFromAudit` 方法，如清单 10-25 所示。`GetServiceRequestsFromAudit` 调用 `GetDashboardAuditQuery` 来获取服务请求审计查询，并将结果返回给调用方法。

```
public async Task> GetServiceRequestsFormAudit(string serviceEngineerEmail = "")
{
var query = Queries.GetDashboardAuditQuery(serviceEngineerEmail);
var serviceRequests = await _unitOfWork.Repository().FindAllInAuditByQuery(query);
return serviceRequests.ToList();
}
```

清单 10-25. `GetServiceRequestsFormAudit` 方法

现在更新 `DashboardViewModel`，使其包含来自 audit 表的服务请求列表，如清单 10-26 所示。

```
using ASC.Models.Models;
using System.Collections.Generic;
namespace ASC.Web.Areas.ServiceRequests.Models
{
public class DashboardViewModel
{
public List ServiceRequests { get; set; }
public List AuditServiceRequests { get; set; }
}
}
```

清单 10-26. 更新后的 `DashboardViewModel` 类

更新 Dashboard 控制器中的 Dashboard 操作，以调用 `GetServiceRequestsFromAudit` 方法并将结果传递回视图，如清单 10-27 所示。

```
public async Task Dashboard()
{
    // 需要查询的状态列表
    var status = new List
    {
        Status.New.ToString(),
        Status.InProgress.ToString(),
        Status.Initiated.ToString(),
        Status.RequestForInformation.ToString()
    };
    List serviceRequests = new List();
    List auditServiceRequests = new List();
    if (HttpContext.User.IsInRole(Roles.Admin.ToString()))
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddDays(-7),
            status);
        auditServiceRequests = await _serviceRequestOperations.GetServiceRequestsFormAudit();
    }
    else if (HttpContext.User.IsInRole(Roles.Engineer.ToString()))
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddDays(-7),
            status,
            serviceEngineerEmail: HttpContext.User.GetCurrentUserDetails().Email);
        auditServiceRequests = await _serviceRequestOperations.GetServiceRequestsFormAudit(
            HttpContext.User.GetCurrentUserDetails().Email);
    }
    else
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddYears(-1),
            status,
            email: HttpContext.User.GetCurrentUserDetails().Email);
    }
    var orderedAudit = auditServiceRequests.OrderByDescending(p => p.Timestamp).ToList();
    return View(new DashboardViewModel {
        ServiceRequests = serviceRequests.OrderByDescending(p => p.RequestedDate).ToList(),
        AuditServiceRequests = orderedAudit
    });
}
```

清单 10-27. 更新后的 `Dashboard` 操作

最后，我们需要对 `Dashboard.cshtml` 进行修改。我们将添加之前为 Service Requests 添加的相同局部视图，但这次我们将从 Model 的 `AuditServiceRequests` 属性传递数据，并将 `IsAudit` 属性设置为 `true`，如清单 10-28 所示。如果用户角色是 `Admin` 或 `Engineer`，我们需要添加一个检查来显示第二个局部视图。在 JQuery 代码中，我们将初始化 `DataTable`。

```html
@model ASC.Web.Areas.ServiceRequests.Models.DashboardViewModel
@using Microsoft.AspNetCore.Http
@inject IHttpContextAccessor UserHttpContext
@using ASC.Models.BaseTypes
@{
    Layout = "_SecureLayout";
}

@await Html.PartialAsync("_ServiceRequestGrid", Model.ServiceRequests, new ViewDataDictionary(ViewData) {
    { "SectionName", "服务请求" },
    { "Id", "tblServiceRequests" },
    { "IsAudit", false }
})
@if (UserHttpContext.HttpContext.User.IsInRole(Roles.Admin.ToString()) ||
    UserHttpContext.HttpContext.User.IsInRole(Roles.Engineer.ToString()))
{
    @await Html.PartialAsync("_ServiceRequestGrid", Model.AuditServiceRequests, new ViewDataDictionary(ViewData) {
        { "SectionName", "最近更新" },
        { "Id", "tblAuditServiceRequests" },
        { "IsAudit", true }
    })
}
@section Scripts{
<script>
    $(document).ready(function () {
        // 初始化 DataTable 以显示服务请求列表
        var table = $('#tblServiceRequests').DataTable({
            'pageLength': 3,
            // 每页显示的记录数
            'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, '全部']],
            // 移除默认排序
            'sorting': [],
            'columns': [{ "visible": false }, { "visible": false }, null, { "width": "20%" }, null, null, null]
        });
        var table = $('#tblAuditServiceRequests').DataTable({
            'pageLength': 3,
            // 每页显示的记录数
            'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, '全部']],
            // 移除默认排序
            'sorting': [],
            'columns': [{ "visible": false }, { "visible": false }, null, { "width": "20%" }, null, null, null, null]
        });
        // 设置 DataTable 样式和要显示的记录数下拉菜单
        $('.tblServiceRequests').css("width", "100%");
        $('select[name$="ServiceRequests_length"]').material_select();
    });
</script>
}
```

清单 10-28. 更新后的 `Dashboard` 视图

运行应用程序并以管理员或服务工程师身份登录，我们应该会看到两个表格，分别显示服务请求和审计信息，如图 10-9 所示。现在，当客户登录并访问其仪表板时，将只显示一个表格，其中包含他自己的服务请求。

![A448765_1_En_10_Fig9_HTML.jpg](img/A448765_1_En_10_Fig9_HTML.jpg)

图 10-9. 包含服务请求审计信息的仪表板视图

仪表板视图所需的最后一项更改是获取管理员角色的统计数据，管理员可以在此处查看由不同服务工程师处理的活跃服务请求（状态为“已发起”和“进行中”）的统计信息。由于我们已经有了 Repository 方法，我们需要提出一个查询，该查询将支持检索状态为“已发起”和“进行中”的服务请求。添加 `GetDashboardServiceEngineersQuery` 方法，该方法将返回如代码清单 10-29 所示的查询。此方法将接收一个状态列表作为参数，遍历所有状态，最后将拼接好的 where 条件返回给调用方法。

```
public static string GetDashboardServiceEngineersQuery(List status)
{
    var finalQuery = string.Empty;
    var statusQueries = new List();
    // 如果传入了状态参数，则添加状态子句。
    foreach (var state in status)
    {
        statusQueries.Add(TableQuery.GenerateFilterCondition("Status", Constants.Equal, state));
    }
    finalQuery = string.Join(string.Format("{0} ", TableOperators.Or), statusQueries);
    return finalQuery;
}
```
代码清单 10-29.
`Queries` 类中的 `GetDashboardServiceEngineersQuery` 方法

在 `IServiceRequestOperations` 接口中创建 `GetActiveServiceRequests` 方法，如代码清单 10-30 所示，该方法将作为业务方法。

```
Task> GetActiveServiceRequests(List status);
```
代码清单 10-30.
`IRequestServiceOperations` 类中的 `GetActiveServiceRequests` 方法

我们需要在 `ServiceRequestOperations` 中实现 `GetActiveServiceRequests` 方法，如代码清单 10-31 所示。`GetActiveServiceRequests` 调用 `GetDashboardServiceEngineersQuery` 来获取活跃服务请求的查询，并调用 repository 的 `FindAllByQuery` 方法，该方法将返回结果。

```
public async Task> GetActiveServiceRequests(List status)
{
    var query = Queries.GetDashboardServiceEngineersQuery(status);
    var serviceRequests = await _unitOfWork.Repository().FindAllByQuery(query);
    return serviceRequests.ToList();
}
```
代码清单 10-31.
`GetActiveServiceRequests` 方法

更新 `DashboardViewModel` 以保存活跃服务请求列表，如代码清单 10-32 所示。

```
using ASC.Models.Models;
using System.Collections.Generic;
namespace ASC.Web.Areas.ServiceRequests.Models
{
    public class DashboardViewModel
    {
        public List ServiceRequests { get; set; }
        public List AuditServiceRequests { get; set; }
        public Dictionary ActiveServiceRequests { get; set; }
    }
}
```
代码清单 10-32.
更新后的 `DashboardViewModel` 类

更新 `Dashboard` 控制器中的 `Dashboard` 操作，以调用 `GetActiveServiceRequests` 方法并将结果传递回视图，如代码清单 10-33 所示。从业务组件返回的所有结果都按服务工程师属性进行分组，然后转换为 `Dictionary<string, int>`，其中包含每个服务工程师对应的服务总数。然后，该字典被分配给 `DashboardViewModel` 的 `ActiveServiceRequests` 属性。

```
public async Task Dashboard()
{
    // 需要查询的状态列表。
    var status = new List
    {
        Status.New.ToString(),
        Status.InProgress.ToString(),
        Status.Initiated.ToString(),
        Status.RequestForInformation.ToString()
    };
    List serviceRequests = new List();
    List auditServiceRequests = new List();
    Dictionary activeServiceRequests = new Dictionary();
    if (HttpContext.User.IsInRole(Roles.Admin.ToString()))
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddDays(-7),
            status);
        auditServiceRequests = await _serviceRequestOperations.GetServiceRequestsFormAudit();
        var serviceEngineerServiceRequests = await _serviceRequestOperations.GetActiveServiceRequests(new List
        {
            Status.InProgress.ToString(),
            Status.Initiated.ToString(),
        });
        if (serviceEngineerServiceRequests.Any())
        {
            activeServiceRequests = serviceEngineerServiceRequests
                .GroupBy(x => x.ServiceEngineer)
                .ToDictionary(p => p.Key, p => p.Count());
        }
    }
    else if (HttpContext.User.IsInRole(Roles.Engineer.ToString()))
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddDays(-7),
            status,
            serviceEngineerEmail: HttpContext.User.GetCurrentUserDetails().Email);
        auditServiceRequests = await _serviceRequestOperations.GetServiceRequestsFormAudit(
            HttpContext.User.GetCurrentUserDetails().Email);
    }
    else
    {
        serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
            DateTime.UtcNow.AddYears(-1),
            status,
            email: HttpContext.User.GetCurrentUserDetails().Email);
    }
    var orderedAudit = auditServiceRequests.OrderByDescending(p => p.Timestamp).ToList();
    return View(new DashboardViewModel {
        ServiceRequests = serviceRequests.OrderByDescending(p => p.RequestedDate).ToList(),
        AuditServiceRequests = orderedAudit,
        ActiveServiceRequests = activeServiceRequests
    });
}
```
代码清单 10-33.
更新后的 `Dashboard` 操作

现在我们需要扩展 `Dashboard.cshtml`，为管理员角色添加活跃服务请求统计信息。使用代码清单 10-34 中的代码追加到 `Dashboard.cshtml`。它首先检查登录用户是否为管理员，如果不是，则不会渲染统计信息集合。对于管理员，它将遍历所有活跃服务请求字典项，并使用 `li` 标签进行渲染。如果没有活跃服务在进行中，则会向管理员显示一条通用消息。


## 服务工程师统计信息

```
@if (UserHttpContext.HttpContext.User.IsInRole(Roles.Admin.ToString()))
{

活跃服务工程师
@if (Model.ActiveServiceRequests.Any())
{
@foreach (var activeServiceRequest in Model.ActiveServiceRequests)
{

@activeServiceRequest.Value@activeServiceRequest.Key

}
}
else
{

暂无活跃服务请求。

}

}
```

代码清单 10-34. 服务工程师统计信息标记代码

**注意**

将以下样式添加到 `style.css` 中，以支持活跃服务工程师部分的垂直滚动条。

```
.height-300px{
height: 300px;
}
.overflow-y{
overflow-y: auto;
}
```

运行应用程序并以管理员身份登录，我们应该会看到服务工程师及其活跃服务请求的集合，如图 10-10 所示。当客户或服务工程师登录系统时，他们将无法看到此部分。

**注意**

为了演示，我在本地开发的 Azure 表存储中，手动将几个 `ServiceRequest` 实体的 `Service Engineer` 属性更新为 `asc.superengineer@gmail.com` 帐户。我还将实体的 `Status` 属性更新为 `InProgress` 和 `Initiated` 值。

测试完成后，我们需要将这些值恢复为旧值。

![A448765_1_En_10_Fig10_HTML.jpg](img/A448765_1_En_10_Fig10_HTML.jpg)

图 10-10. 仪表板视图中的活跃服务工程师部分

如果没有活跃服务请求，则会向管理员显示“暂无活跃服务请求”消息，如图 10-11 所示。

![A448765_1_En_10_Fig11_HTML.jpg](img/A448765_1_En_10_Fig11_HTML.jpg)

图 10-11. 暂无活跃服务请求消息

## 服务请求详情视图

到目前为止，在本章中，我们已经开发了用于创建新服务请求的页面，以及一个对所有用户角色通用但根据登录用户角色显示不同信息的仪表板视图。在这两个页面中，我们都没有提供使用新信息更新服务请求或更改服务请求状态的选项。在本节中，我们将创建服务请求详情视图，该视图可用于查看服务的详细信息，并提供更新信息的选项。用户可以通过单击特定服务的查看图标，从仪表板导航到服务请求详情视图。

首先，我们将在 `ServiceRequests` 区域的 `ServiceRequestController` 中创建一个名为 `ServiceRequestDetails` 的 `GET` 操作，如代码清单 10-35 所示，该操作将返回服务请求详情视图。

```
[HttpGet]
public async Task ServiceRequestDetails(string id)
{
return View();
}
```

代码清单 10-35. `ServiceRequestDetails` 操作

在 `ServiceRequests` 区域的 `Views/ServiceRequest` 文件夹中创建相应的 `ServiceRequestDetails.cshtml` 文件，如代码清单 10-36 所示。目前，该视图是空白的，我们将在本节稍后添加更多显示逻辑。

```
@{
Layout = "_SecureLayout";
}
```

代码清单 10-36. `ServiceRequestDetails` 视图

现在，我们将添加从仪表板视图到服务请求详情视图的重定向。在 `Dashboard.cshtml` 中为查看图标添加 JQuery 点击事件，如代码清单 10-37 所示。在点击事件中，我们将根据查看图标从相应的 `DataTable`（主服务请求表或审计表）中获取 `RowKey`。然后，我们将使用服务请求的 `id` 导航到服务详情操作。

```
// 点击查看图标时，根据 RowKey 重定向到服务请求详情视图
$(document).on('click', '.view', function () {
var tableId = '#' + $(this).parents('table').attr('id');
var serviceRequest = $(tableId).DataTable().row($(this).parents('tr')).data();
// 对于服务请求表，使用 RowKey 填充 id
var id = serviceRequest[0];
// 对于服务请求审计表，通过使用 '-' 分割分区键来填充 id
if (tableId.indexOf('Audit') >= 0)
id = serviceRequest[1].substring(serviceRequest[1].indexOf('-') + 1, serviceRequest[1].length);
window.location.href = '@Url.Action("ServiceRequestDetails",
"ServiceRequest",
new { Area = "ServiceRequests" })?Id=' + id;
});
```

代码清单 10-37. 仪表板视图上查看图标的 JQuery 点击事件

在服务请求详情视图中，我们将显示服务请求的详细信息以及审计信息。为了同时获取服务请求及其审计数据，我们需要构建可用于从 `ServiceRequest` Azure 表存储中检索数据的查询。在 `ASC.Models` 项目的 `Queries` 类中添加 `GetServiceRequestDetailsQuery` 和 `GetServiceRequestAuditDetailsQuery` 方法，如代码清单 10-38 所示。

```
public static string GetServiceRequestDetailsQuery(string id)
{
return TableQuery.GenerateFilterCondition("RowKey", Constants.Equal, id);
}
public static string GetServiceRequestAuditDetailsQuery(string id)
{
return TableQuery.GenerateFilterCondition("PartitionKey", Constants.Equal, id);
}
```

代码清单 10-38. `Queries` 类中的服务请求详情查询方法

为了获取服务请求及其审计详情，我们需要在 `IServiceRequestOperations` 接口中添加 `GetServiceRequestByRowKey` 和 `GetServiceRequestAuditByPartitionKey` 方法，如代码清单 10-39 所示。这些方法将作为业务方法，从 Web 项目中调用。

```
Task GetServiceRequestByRowKey(string id);
Task> GetServiceRequestAuditByPartitionKey(string id);
```

代码清单 10-39. `IServiceRequestOperations` 接口中的 `GetServiceRequestByRowKey` 和 `GetServiceRequestAuditByPartitionKey` 方法

我们需要在 `ServiceRequestOperations` 中实现 `GetServiceRequestByRowKey` 和 `GetServiceRequestAuditByPartitionKey` 方法，如代码清单 10-40 所示。`GetServiceRequestByRowKey` 调用 `GetServiceRequestDetailsQuery` 来获取服务请求查询的详细信息，并将结果返回给调用方法。`GetServiceRequestAuditByPartitionKey` 调用 `GetServiceRequestAuditDetailsQuery` 来获取服务请求的审计详情，并将结果返回给调用方法。


```
public async Task GetServiceRequestByRowKey(string id)
{
    var query = Queries.GetServiceRequestDetailsQuery(id);
    var serviceRequests = await _unitOfWork.Repository().FindAllByQuery(query);
    return serviceRequests.FirstOrDefault();
}
public async Task<List> GetServiceRequestAuditByPartitionKey(string id)
{
    var query = Queries.GetServiceRequestAuditDetailsQuery(id);
    var serviceRequests = await _unitOfWork.Repository().FindAllInAuditByQuery(query);
    return serviceRequests.ToList();
}
```

代码清单 10-40.
`GetServiceRequestByRowKey` 和 `GetServiceRequestAuditByPartitionKey` 方法

在 `ASC.Web` 项目的 `ServiceRequests` 区域下创建一个名为 `UpdateServiceRequestViewModel` 的新视图模型，通过扩展 `NewServiceRequestViewModel` 来实现，如代码清单 10-41 所示。此视图模型主要用于更新服务请求信息，并包含 `NewServiceRequestViewModel` 中不存在的属性，如 `RowKey`、`PartitionKey` 等。

```csharp
using System;
using System.ComponentModel.DataAnnotations;
namespace ASC.Web.Areas.ServiceRequests.Models
{
    public class UpdateServiceRequestViewModel : NewServiceRequestViewModel
    {
        public string RowKey { get; set; }
        public string PartitionKey { get; set; }
        [Required]
        [Display(Name = "服务工程师")]
        public string ServiceEngineer { get; set; }
        [Required]
        [Display(Name = "状态")]
        public string Status { get; set; }
    }
}
```

代码清单 10-41.
`UpdateServiceRequestViewModel` 类

在 `ServiceRequests` 区域的 `Models` 文件夹中创建 `ServiceRequestDetailViewModel` 类，如代码清单 10-42 所示。目前，它将包含两个属性，用于保存服务请求及其相应审计信息的数据。

```csharp
using ASC.Models.Models;
using System.Collections.Generic;
namespace ASC.Web.Areas.ServiceRequests.Models
{
    public class ServiceRequestDetailViewModel
    {
        public UpdateServiceRequestViewModel ServiceRequest { get; set; }
        public List<ServiceRequestAudit> ServiceRequestAudit { get; set; }
    }
}
```

代码清单 10-42.
`ServiceRequestDetailViewModel` 类

更新 `ServiceRequestMappingProfile` 类中的 `AutoMapper` 映射，以支持 `UpdateServiceRequestViewModel` 与 `ServiceRequest` 模型之间的相互转换，如代码清单 10-43 所示。

```csharp
CreateMap<UpdateServiceRequestViewModel, ServiceRequest>();
CreateMap<ServiceRequest, UpdateServiceRequestViewModel>();
```

代码清单 10-43.
更新后的 `ServiceRequestMappingProfile` 类

更新 `ServiceRequest` 控制器的 `ServiceRequestDetails` 操作，如代码清单 10-44 所示。在该操作中，我们调用 `GetServiceRequestByRowKey` 和 `GetServiceRequestAuditByPartitionKey` 方法来获取服务请求相关信息。执行用户访问检查，以确保登录用户有权查看服务请求详情。车辆名称和类型从主数据缓存中填充，状态从 `Status` 枚举中检索，所有服务工程师角色的用户通过 `UserManager<>` 获取。所有集合都存储在 `ViewBag` 中，以便在视图中显示。最后，将 `ServiceRequestDetailViewModel` 返回给视图。

```
using Microsoft.AspNetCore.Mvc;
// 为简洁起见，省略了 using 语句。
namespace ASC.Web.Areas.ServiceRequests.Controllers
{
[Area("ServiceRequests")]
public class ServiceRequestController : BaseController
{
private readonly IServiceRequestOperations _serviceRequestOperations;
private readonly IMapper _mapper;
private readonly IMasterDataCacheOperations _masterData;
private readonly UserManager _userManager;
public ServiceRequestController(IServiceRequestOperations operations, IMapper mapper, IMasterDataCacheOperations masterData, UserManager userManager)
{
_serviceRequestOperations = operations;
_mapper = mapper;
_masterData = masterData;
_userManager = userManager;
}
// 为简洁起见，省略了代码。
[HttpGet]
public async Task ServiceRequestDetails(string id)
{
var serviceRequestDetails = await _serviceRequestOperations.GetServiceRequestByRowKey(id);
// 访问检查
if (HttpContext.User.IsInRole(Roles.Engineer.ToString())
&& serviceRequestDetails.ServiceEngineer != HttpContext.User.GetCurrentUserDetails().Email)
{
throw new UnauthorizedAccessException();
}
if (HttpContext.User.IsInRole(Roles.User.ToString())
&& serviceRequestDetails.PartitionKey != HttpContext.User.GetCurrentUserDetails().Email)
{
throw new UnauthorizedAccessException();
}
var serviceRequestAuditDetails = await _serviceRequestOperations.GetServiceRequestAuditByPartitionKey(
serviceRequestDetails.PartitionKey + "-" + id);
// 选择列表数据
var masterData = await _masterData.GetMasterDataCacheAsync();
ViewBag.VehicleTypes = masterData.Values.Where(p => p.PartitionKey == MasterKeys.VehicleType.ToString()).ToList();
ViewBag.VehicleNames = masterData.Values.Where(p => p.PartitionKey == MasterKeys.VehicleName.ToString()).ToList();
ViewBag.Status = Enum.GetValues(typeof(Status)).Cast().Select(v => v.ToString()).ToList();
ViewBag.ServiceEngineers = await _userManager.GetUsersInRoleAsync(Roles.Engineer.ToString());
return View(new ServiceRequestDetailViewModel
{
ServiceRequest = _mapper.Map(serviceRequestDetails),
ServiceRequestAudit = serviceRequestAuditDetails.OrderByDescending(p => p.Timestamp).ToList()
});
}
}
}
```

清单 10-44. 更新后的 `ServiceRequestDetails` 操作

服务请求详情视图是一个简单的视图，包含两个部分：详情部分和审计部分。在详情部分，我们显示与服务请求相关的所有详细信息；而在审计部分，我们显示一个包含所有审计项的表格。

在详情部分，只有管理员可以编辑服务工程师字段。而管理员或服务工程师可以编辑状态字段（只有当状态为 `PendingCustomerApproval` 时，客户才能编辑状态字段）。在任何时候，任何人都不能编辑服务请求的基本信息，例如车辆名称、类型和请求日期。客户、管理员和服务工程师可以随时更改请求的服务。

详情视图中的所有控件都使用传统的 HTML 标签和 `asp-for` 绑定进行渲染。车辆名称、类型和请求日期通过 `disabled` 属性禁用。`RowKey`、`PartitionKey` 和 `RequestedDate` 放置在隐藏字段中，以便在更新操作中随表单一起提交。所有控件都放置在一个表单内，该表单可在点击更新按钮时提交到服务器操作。审计详情部分通过 `_ServiceRequestGrid` 分部视图渲染，并传递 `ServiceRequestDetailViewModel` 模型的 `ServiceRequestAudit` 参数。`DataTable`、`Select` 和日期选择器控件使用 Materialize 样式在 JQuery 中初始化。服务请求详情视图如清单 10-45 所示。

```
@model ASC.Web.Areas.ServiceRequests.Models.ServiceRequestDetailViewModel
@using Microsoft.AspNetCore.Http
@using ASC.Models.BaseTypes
@inject IHttpContextAccessor UserHttpContext
@{
    Layout = "_SecureLayout";
}
@{
    // 计算服务工程师和状态禁用逻辑
    string serviceEngineerDisabled = null;
    if (!UserHttpContext.HttpContext.User.IsInRole(Roles.Admin.ToString()))
    {
        serviceEngineerDisabled = "disabled";
    }
    string statusDisabled = null;
    if (!UserHttpContext.HttpContext.User.IsInRole(Roles.Admin.ToString()) &&
        !UserHttpContext.HttpContext.User.IsInRole(Roles.Engineer.ToString()))
    {
        statusDisabled = "disabled";
    }
    // 仅当原始状态为“待客户审批”时，客户才能更新状态。
    if (UserHttpContext.HttpContext.User.IsInRole(Roles.User.ToString()) &&
        Model.ServiceRequest.Status == Status.PendingCustomerApproval.ToString())
    {
        statusDisabled = null;
        ViewBag.Status = new List { "Completed", "RequestForInformation" };
    }
}

@* 详情部分 *@

服务请求详情

请选择一个

请选择一个

请选择一个

请选择一个

更新
发送

@await Html.PartialAsync("_ServiceRequestGrid", Model.ServiceRequestAudit, new ViewDataDictionary(ViewData) {
    { "SectionName", "最近更新" },
    { "Id", "tblAuditServiceRequests" },
    { "IsAudit", true }
})

@section Scripts{
    <script>
        $(document).ready(function () {
            // 初始化 DataTable 以显示服务请求列表
            var table = $('.tblServiceRequests').DataTable({
                'pageLength': 3,
                // 每页显示的记录数
                'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, '全部']],
                // 移除默认排序
                'sorting': [],
                'columns': [{ "visible": false }, { "visible": false }, null, { "width": "20%" }, null, null, null, { "visible": false }]
            });
            // 设置 DataTable 和每页显示记录数下拉菜单的样式
            $('.tblServiceRequests').css("width", "100%");
            $('select[name$="ServiceRequests_length"]').material_select();
            // 初始化日期选择器
            $('.datepicker').pickadate({
                selectMonths: true,
                selectYears: 15
            });
            // 初始化 Material Select
            $('select').material_select();
            $("select[required]").css({ display: "block", position: 'absolute', visibility: 'hidden' })
        });
    </script>
}

清单 10-45.
服务请求详情视图
```

在 `ServiceRequest` 控制器中创建一个名为 `UpdateServiceRequestDetails` 的 POST 操作，如清单 10-46 所示。该 POST 操作将 `UpdateServiceRequestViewModel` 作为输入，并使用 `IServiceRequestOperations` 的 `UpdateServiceRequestAsync` 方法更新服务请求。操作方法将根据尝试更新值的用户角色来更新状态和服务工程师字段。客户只能在服务请求状态为 `PendingCustomerApproval` 时更新其状态。成功更新后，控制权将重定向到带有相应 `RowKey` 的 `ServiceRequestDetails` 操作。

```csharp
[HttpPost]
public async Task UpdateServiceRequestDetails(UpdateServiceRequestViewModel serviceRequest)
{
    var originalServiceRequest = await _serviceRequestOperations.GetServiceRequestByRowKey(serviceRequest.RowKey);
    originalServiceRequest.RequestedServices = serviceRequest.RequestedServices;

    // 仅当用户角色为管理员或工程师时更新状态
    // 或者当状态仅为“待客户审批”时，客户可以更新状态
    if (HttpContext.User.IsInRole(Roles.Admin.ToString()) ||
        HttpContext.User.IsInRole(Roles.Engineer.ToString()) ||
        (HttpContext.User.IsInRole(Roles.User.ToString()) && originalServiceRequest.Status == Status.PendingCustomerApproval.ToString()))
    {
        originalServiceRequest.Status = serviceRequest.Status;
    }

    // 仅当用户角色为管理员时更新服务工程师字段
    if (HttpContext.User.IsInRole(Roles.Admin.ToString()))
    {
        originalServiceRequest.ServiceEngineer = serviceRequest.ServiceEngineer;
    }

    await _serviceRequestOperations.UpdateServiceRequestAsync(originalServiceRequest);

    return RedirectToAction("ServiceRequestDetails", "ServiceRequest",
        new { Area = "ServiceRequests", Id = serviceRequest.RowKey });
}
```

代码清单 10-46.
`UpdateServiceRequestDetails` 操作

运行应用程序并以管理员身份登录，通过点击查看图标从仪表板导航至任意服务请求。此时应看到如图 10-12 所示的服务请求详情视图。

![A448765_1_En_10_Fig12_HTML.jpg](img/A448765_1_En_10_Fig12_HTML.jpg)

图 10-12. 服务请求详情视图

指派一名服务工程师，将服务请求状态从“新建”更改为“已启动”，然后点击更新按钮。服务请求详情将被更新，并重定向至相同的服务请求详情视图。更新后的服务请求详情及审计信息如图 10-13 所示。

![A448765_1_En_10_Fig13_HTML.jpg](img/A448765_1_En_10_Fig13_HTML.jpg)

图 10-13. 更新后的服务请求详情视图

当服务工程师登录系统时，他应能在自己的队列中看到已启动的服务请求，并查看详情，如图 10-14 所示。

![A448765_1_En_10_Fig14_HTML.jpg](img/A448765_1_En_10_Fig14_HTML.jpg)

图 10-14. 服务工程师视角的服务请求详情视图

服务工程师可以将状态更改为“进行中”，并继续推进服务请求进度。当客户登录系统时，他应能看到更新后的服务请求详情，如图 10-15 所示。

![A448765_1_En_10_Fig15_HTML.jpg](img/A448765_1_En_10_Fig15_HTML.jpg)

图 10-15. 客户视角的服务请求详情视图

随着时间的推移，服务工程师可能完成所有所需服务，并将服务状态标记为“待客户审批”。此时，当客户登录系统时，他应看到状态字段仅启用两个选项：“已完成”和“请求信息”，用于将服务请求标记为完成或寻求更多信息。客户可以选择任一状态并点击更新，随后管理员和服务工程师的工作流将启动。

当管理员登录时，他将无法在自己的服务请求队列中看到该服务请求（由于我们在仪表板服务请求表中应用了服务请求状态过滤器），但他可以从最近更新网格中导航至该服务请求。现在他可以像之前操作一样对服务请求执行操作。同样，服务工程师也可以更新服务请求的状态。

![A448765_1_En_10_Fig16_HTML.jpg](img/A448765_1_En_10_Fig16_HTML.jpg)

图 10-16. 已完成的服务请求详情视图

## 使用 DataAnnotation 特性进行自定义验证

数据完整性和一致性是任何现代应用程序成功的关键因素。随着数据接口的不断增长以及数据采集和摄入渠道的多样化，维护数据质量成为许多应用程序面临的典型挑战。此外，复杂的业务需求和复杂的集成增加了维护一致且优质数据条件的风险。当前趋势表明，许多组织在数据清洗技术上投入的时间和精力比以往任何时候都多，以确保自动化业务决策的准确性。

降低数据脆弱性风险的一种方法是设计一个良好的验证框架，确保所有数据在进入业务组件方法之前都经过彻底验证。幸运的是，ASP.NET Core 提供了良好的验证特性，应用程序可以通过这些特性验证数据的类型、大小、格式、范围等。这种验证通常称为模型验证。

以下是 ASP.NET Core 提供的一些主要 `DataAnnotation` 特性，可以装饰在模型的任何属性之上。

1.  `Required`：使属性成为必填项。
2.  `StringLength`：验证字符串属性的长度不超过给定的最大长度。
3.  `Range`：验证属性值在给定范围内。
4.  `RegularExpression`：验证数据与指定的正则表达式匹配。
5.  `Phone`：验证属性具有电话号码格式。
6.  `Compare`：验证模型中的两个属性匹配。
7.  `EmailAddress`：验证属性具有电子邮件格式。
8.  `Url`：验证属性具有 URL 格式。

在 ASP.NET Core 中，模型验证甚至在到达控制器操作之前就已发生，所有模型验证错误将存在于 `ModelState` 中。在控制器操作中，我们需要检查 `ModelState.IsValid` 以判断是否存在模型验证错误，并采取相应措施。

有时，ASP.NET Core 提供的默认验证特性不足以满足业务验证需求。这些自定义验证可以通过从 `ValidationAttribute` 创建自定义验证特性或在模型上实现 `IValidatableObject` 来实现。在汽车服务中心应用程序中，我们将通过以下用例来定义自定义验证。

1.  如果请求日期距离当前日期超过 90 天，则无法提交服务请求。
2.  如果管理员在过去 90 天内拒绝了客户的服务请求，则客户无法提交新的服务请求。

我们将首先在 `ASC.Utilities` 项目中创建一个名为 `ValidationAttributes` 的文件夹。在 `ValidationAttributes` 文件夹中创建一个名为 `FutureDateAttribute` 的类，如代码清单 10-47 所示。该类实现了 `ValidationAttribute` 和 `IClientModelValidator`，分别用于实现服务器端和客户端验证。`FutureDateAttribute` 接受一个 `int` 参数，通过该参数我们可以指定验证特性在验证 `DateTime` 值时应考虑的天数。我们将重写 `ValidationAttribute` 的 `IsValid` 方法，在其中检查 `DateTime` 值是否在距离当前日期指定天数的允许范围内。

我们将实现 `IClientModelValidator` 接口的 `AddValidation` 方法，该方法将帮助我们设置客户端 `data-val` 自定义属性，从而实现客户端自定义验证。

```csharp
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
using System;
using System.ComponentModel.DataAnnotations;
namespace ASC.Utilities.ValidationAttributes
{
public class FutureDateAttribute : ValidationAttribute, IClientModelValidator
{
private readonly int _days;
private readonly string _errorMessage = "日期不能超过当前日期后的 {0} 天。";
private FutureDateAttribute() { }
public FutureDateAttribute(int days)
{
_days = days;
}
protected override ValidationResult IsValid(object value, ValidationContext validationContext)
{
var date = (DateTime)value;
if (date > DateTime.UtcNow.AddDays(_days))
return new ValidationResult(string.Format(_errorMessage, _days));
return ValidationResult.Success;
}
public void AddValidation(ClientModelValidationContext context)
{
context.Attributes.Add("data-val-futuredate", string.Format(_errorMessage, _days));
context.Attributes.Add("data-val-futuredate-days", _days.ToString());
}
}
}
```

代码清单 10-47. `FutureDateAttribute` 类

在 `NewServiceRequestViewModel` 的 `RequestedDate` 属性上装饰 `FutureDate` 特性，如代码清单 10-48 所示。

```csharp
[Required]
[FutureDate(90)]
[Display(Name = "请求日期")]
public DateTime? RequestedDate { get; set; }
```

代码清单 10-48. `FutureDate` 特性的使用

运行应用程序，导航到“新建服务请求”页面。输入一个距离当前日期超过 90 天的未来日期，然后点击“创建”。我们应该会看到自定义验证错误消息，如图 10-17 所示。

![A448765_1_En_10_Fig17_HTML.jpg](img/A448765_1_En_10_Fig17_HTML.jpg)

图 10-17. “新建服务请求”屏幕上的未来日期验证

我们实现的验证是服务器端验证。现在我们将实现客户端验证。更新`init.js`文件，如代码清单 10-49 所示，包含一个实际执行验证的验证方法，以及一个适配器，该适配器将验证函数添加到输入字段（本例中为“请求日期”）的验证列表中。验证适配器将参数（特别是来自`data-val-futuredate-days`的天数值）附加到验证函数。验证函数获取选定的请求日期，并与计算出的未来日期（当前 UTC 日期 + `data-val-futuredate-days`值）进行比较，如果请求日期在计算出的未来日期之前，则验证函数返回`true`，否则返回`false`。验证错误消息将从`data-val-futuredate`特性中提取，并显示在验证摘要`div`中。

```javascript
(function ($) {
$(function () {
$('.button-collapse').sideNav();
$('.parallax').parallax();
//阻止浏览器后退和前进按钮。
if (window.history && window.history.pushState) {
window.history.pushState('forward', '', '');
$(window).on('popstate', function (e) {
window.history.pushState('forward', '', '');
e.preventDefault();
});
}
//阻止整个窗口的右键单击
$(document).ready(function () {
$(window).on("contextmenu", function () {
return false;
});
$('#selectCulture').material_select();
});
}); // document ready 结束
// 未来日期验证方法。
$.validator.addMethod('futuredate', function (value, element, params) {
var selectedDate = new Date(value),
now = new Date(),
futureDate = new Date(),
todaysUtcDate = new Date(now.getUTCFullYear(), now.getUTCMonth(), now.getUTCDate(), now.getUTCHours(), now.getUTCMinutes(), now.getUTCSeconds());
futureDate.setDate(todaysUtcDate.getDate() + parseInt(params[0]));
if (selectedDate >= futureDate) {
return false;
}
return true;
});
// 添加未来日期适配器。
$.validator.unobtrusive.adapters.add('futuredate',
['days'],
function (options) {
options.rules['futuredate'] = [parseInt(options.params['days'])];
options.messages['futuredate'] = options.message;
});
})(jQuery); // jQuery 命名空间结束
```

代码清单 10-49.
用于 FutureDate 验证的 JQuery 验证函数

运行应用程序，导航到“新建服务请求”屏幕。输入一个距离当前日期超过 90 天的未来日期，然后点击“创建”。我们应该会看到验证错误消息，如图 10-18 所示。

![A448765_1_En_10_Fig18_HTML.jpg](img/A448765_1_En_10_Fig18_HTML.jpg)

图 10-18.
“新建服务请求”屏幕上的客户端未来日期验证

我们将实现的下一个验证将检查即将提交新服务请求的客户在过去 90 天内是否有被拒绝的服务。如果存在被拒绝的服务请求，则客户需要联系汽车服务中心来处理新的服务请求。我们将使用 ASP.NET Core 的远程验证功能来实现此验证。

在`NewServiceRequestViewModel`的`RequestedDate`属性上装饰`RemoteAttribute`，如代码清单 10-50 所示。`RemoteAttribute`将操作、控制器和区域作为参数，此配置告诉远程验证使用指定的操作来验证数据。

```csharp
[Required]
[FutureDate(90)]
[Remote(action: "CheckDenialService", controller: "ServiceRequest", areaName: "ServiceRequests")]
[Display(Name = "请求日期")]
public DateTime? RequestedDate { get; set; }
```

代码清单 10-50.
Remote 特性的使用

现在，我们将在`ServiceRequests`区域的`ServiceRequest`控制器中创建该操作，如代码清单 10-51 所示。

```csharp
public async Task CheckDenialService(DateTime requestedDate)
{
var serviceRequests = await _serviceRequestOperations.GetServiceRequestsByRequestedDateAndStatus(
DateTime.UtcNow.AddDays(-90),
new List() { Status.Denied.ToString() },
HttpContext.User.GetCurrentUserDetails().Email);
if (serviceRequests.Any())
return Json(data: $"在过去 90 天内存在一个被拒绝的服务请求。请联系 ASC 管理员。");
return Json(data: true);
}
```

代码清单 10-51.
CheckDenialService 操作

运行应用程序，导航到“新建服务请求”屏幕，输入服务请求详细信息，然后点击“创建”。应该会出现一条验证错误消息，如图 10-19 所示。

注意
确保尝试创建服务请求的用户在过去 90 天内至少有一个被拒绝的服务。

![A448765_1_En_10_Fig19_HTML.jpg](img/A448765_1_En_10_Fig19_HTML.jpg)

图 10-19.
拒绝服务验证

## 添加国际化支持

汽车服务中心应用程序是为一家虚构的美国汽车服务公司设计的系统。尽管该应用程序主要支持英语，但为了覆盖更广泛的受众，汽车服务中心应用程序应扩展以支持多种文化和语言。

国际化是通过添加多语言支持，将 Web 应用程序转变为全球化应用程序的过程。国际化是两个重要过程的结合：全球化和本地化。全球化是扩展应用程序以支持多种文化（语言和区域）的过程。本地化是为特定文化定制应用程序的过程。ASP.NET Core 为创建本地化的 Web 应用程序提供了良好的支持。对于汽车服务中心应用程序，我们将配置美国英语（`en-US`）和墨西哥西班牙语（`es-MX`）。

我们将从在`Startup`类的`ConfigureServices`方法中配置本地化开始，如清单 10-52 所示。`AddLocalization`将本地化服务添加到服务容器中，并将资源路径配置为项目中的 Resource 文件夹。`AddViewLocalization`用于支持本地化的视图文件（例如`Index.es.cshtml`文件）。`AddDataAnnotationsLocalization`添加了对本地化 DataAnnotation 验证消息的支持。应用程序支持的文化列表也在`Startup`类的`ConfigureServices`方法中配置。每个请求的默认文化被配置为`en-US`。

```
services.AddLocalization(options => options.ResourcesPath = "Resources");
services
.AddMvc(o => { o.Filters.Add(typeof(CustomExceptionFilter)); })
.AddJsonOptions(options => options.SerializerSettings.ContractResolver = new DefaultContractResolver())
.AddViewLocalization(LanguageViewLocationExpanderFormat.Suffix, options => { options.ResourcesPath = "Resources"; })
.AddDataAnnotationsLocalization();
services.Configure(
opts =>
{
var supportedCultures = new List
{
new CultureInfo("en-US"),
new CultureInfo("es-MX")
};
opts.DefaultRequestCulture = new RequestCulture("en-US");
// 格式化数字、日期等
opts.SupportedCultures = supportedCultures;
// 我们已本地化的 UI 字符串
opts.SupportedUICultures = supportedCultures;
});
```

清单 10-52. 在 `Startup` 类中添加本地化服务

我们使用如清单 10-53 所示的 `RequestLocalization` 中间件来配置默认提供程序以保留文化。`RequestLocalization` 中间件支持三个默认的文化提供程序。该中间件在 `Startup` 类的 `Configure` 方法中进行配置。

1.  `QueryStringRequestCultureProvider`

2.  `AcceptLanguageHeaderRequestCultureProvider`

3.  `CookieRequestCultureProvider`

```
var options = app.ApplicationServices.GetService>();
app.UseRequestLocalization(options.Value);
```

清单 10-53. `RequestLocalization` 中间件配置

现在我们将添加独立的资源文件，一个用于英语内容，另一个用于西班牙语内容。默认情况下，我们将在整个应用程序中使用英语，并将所有对应的西班牙语翻译文本保存在西班牙语资源文件中。因此，当使用 `es-MX` 文化的新用户使用该应用程序时，所有英语文本都将被替换为对应的西班牙语版本。

在 `ASC.Web` 项目中创建一个名为 `Resources` 的文件夹。右键单击该文件夹，选择添加新项，选择资源文件，并将其命名为 `SharedResources.es.resx`。添加一个名为 `SectionHeader_ServiceRequests_Text` 的条目，并添加“Solicitudes de servicio”（“Service Requests”的西班牙语翻译）作为其对应的值，如图 10-20 所示。

![A448765_1_En_10_Fig20_HTML.jpg](img/A448765_1_En_10_Fig20_HTML.jpg)

图 10-20. 西班牙语资源文件

类似地，添加一个名为 `SharedResources.resx` 的英语资源文件，如图 10-21 所示。

![A448765_1_En_10_Fig21_HTML.jpg](img/A448765_1_En_10_Fig21_HTML.jpg)

图 10-21. 英语资源文件

在项目的根目录下创建一个名为 `SharedResources` 的类，如清单 10-54 所示。这对于跨多个页面和整个应用程序共享的资源是必需的。

```
namespace ASC.Web
{
public class SharedResources
{
}
}
```

清单 10-54. `SharedResources` 类

注意

`SharedResources` 类应与项目的根目录具有相同的命名空间。另一个需要记住的重要点是，资源文件应与 `SharedResources` 类同名。

我们将创建一个简单的局部视图，允许用户选择他们感兴趣的文化，以便将其应用于整个应用程序。在 `ASC.Web` 项目的 `Views/Shared` 文件夹下创建 `_SelectCulture.cshtml`，如清单 10-55 所示。在局部视图中，我们将获取所有 `SupportedUICultures`（在 `Startup` 类中配置的）并将其显示在 `Select` 标签中。当我们点击保存按钮时，所选文化将被提交到 `Home` 控制器的 `SetCulture` 操作。

```
@using System.Threading.Tasks
@using Microsoft.AspNetCore.Builder
@using Microsoft.AspNetCore.Localization
@using Microsoft.AspNetCore.Mvc.Localization
@using Microsoft.Extensions.Options
@inject IViewLocalizer Localizer
@inject IOptions LocOptions
@{
var requestCulture = Context.Features.Get();
var cultureItems = LocOptions.Value.SupportedUICultures
.Select(c => new SelectListItem { Value = c.Name, Text = c.DisplayName })
.ToList();
}

保存
发送
```

清单 10-55. 选择文化的局部视图

为了初始化 `Select` 标签的 Material 样式。在 `init.js` 文件中进行以下代码更改，如清单 10-56 所示。

```
//阻止整个窗口的右键单击
$(document).ready(function () {
$(window).on("contextmenu", function () {
return false;
});
$('#selectCulture').material_select();
});
```

清单 10-56. 文化选择标签的 Material 样式

现在我们需要更新 `_Layout.cshtml` 和 `_SecureLayout.cshtml`，以包含选择文化的局部视图。我们将把该局部视图包含在布局的页脚部分。`_Layout.cshtml` 修改后如清单 10-57 所示。

```

由 Materialize 提供技术支持

@await Html.PartialAsync("_SelectCulture")

```

清单 10-57. 更新后的布局，包含选择文化的局部视图

`_SecureLayout.cshtml` 修改后如清单 10-58 所示。

```

由 Materialize 提供技术支持

@await Html.PartialAsync("_SelectCulture")

```

清单 10-58. 更新后的安全布局，包含选择文化的局部视图

注意

在 `_SecureLayout.cshtml` 中，我使用了另一个 `footer-copyright` CSS 样式（来自 MaterializeCSS），以避免屏幕底部出现空白区域的小 CSS 故障。额外的 `footer` div 标签没有其他特定原因。

`Home` 控制器的 `SetCulture` 操作如清单 10-59 所示。该操作将文化和返回 URL 作为参数，设置文化 Cookie 并重定向到返回 URL。

```
[HttpPost]
public IActionResult SetCulture(string culture, string returnUrl)
{
Response.Cookies.Append(
CookieRequestCultureProvider.DefaultCookieName,
CookieRequestCultureProvider.MakeCookieValue(new RequestCulture(culture)),
new CookieOptions { Expires = DateTime.UtcNow.AddYears(1) }
);
return LocalRedirect(returnUrl);
}
```

清单 10-59. `SetCulture` 操作

最后需要完成的更改是在视图（View）中，我们应该使用本地化字符串（来自资源文件的字符串内容）来渲染文本。我们将在 `Dashboard` 视图中使用已创建的本地化字符串。如清单 10-60 所示，在 `Dashboard.cshtml` 中添加本地化命名空间并注入 `IHtmlLocalizer`。

```
@using Microsoft.AspNetCore.Mvc.Localization
@inject IHtmlLocalizer SharedLocalizer
清单 10-60.
本地化命名空间
```

为了使用本地化键，请按照清单 10-61 所示，修改 `Dashboard.cshtml` 中的“服务请求”网格区域名称。

```
@await Html.PartialAsync("_ServiceRequestGrid", Model.ServiceRequests, new ViewDataDictionary(ViewData) {
{ "SectionName", SharedLocalizer["SectionHeader_ServiceRequests_Text"] },
{ "Id", "tblServiceRequests" },
{ "IsAudit", false }
})
清单 10-61.
本地化键的使用
```

运行应用程序，对于普通布局和安全布局，应分别如图 10-22 和图 10-23 所示，可以看到“区域性”局部视图。

![A448765_1_En_10_Fig23_HTML.jpg](img/A448765_1_En_10_Fig23_HTML.jpg)

图 10-23.

安全布局中的“区域性”局部视图

![A448765_1_En_10_Fig22_HTML.jpg](img/A448765_1_En_10_Fig22_HTML.jpg)

图 10-22.

普通布局中的“区域性”局部视图

将区域性更改为西班牙语并点击保存，服务请求网格的区域名称将使用西班牙语资源文件中的内容，如图 10-24 所示。将区域性切换回英语，区域名称应相应恢复。通过类似的方式，整个应用程序都可以实现本地化。

![A448765_1_En_10_Fig24_HTML.jpg](img/A448765_1_En_10_Fig24_HTML.jpg)

图 10-24.

仪表板中显示的本地化名称

我们使用了共享资源（Shared Resources）方法来实现汽车服务中心应用程序的本地化。通过这种方式，我们可以实现键的可重用性，例如，同一个字符串可以在多个页面的多个位置使用。此外，共享资源还有助于将现有的资源文件迁移到 ASP.NET Core 应用程序中。

另一种方法是为不同的视图提供不同的资源文件，并为资源文件建立与视图类似的文件夹结构。例如，`HomeController` 的西班牙语资源文件应放置在 `Resources/Controllers/HomeController.es.resx`。

现在，我们将本地化在客户端或服务器端通过 `DataAnnotation` 验证显示给用户的验证错误消息。我们需要在 `Startup` 类的 `ConfigureServices` 方法中配置 `DataAnnotation` 本地化，以使用 `SharedResources`，如清单 10-62 所示。

```
services
.AddMvc(o => { o.Filters.Add(typeof(CustomExceptionFilter)); })
.AddJsonOptions(options => options.SerializerSettings.ContractResolver = new DefaultContractResolver())
.AddViewLocalization(LanguageViewLocationExpanderFormat.Suffix, options => { options.ResourcesPath = "Resources"; })
.AddDataAnnotationsLocalization(options => { options.DataAnnotationLocalizerProvider = (type, factory) =>
factory.Create(typeof(SharedResources));
});
清单 10-62.
在 Startup 类中配置 DataAnnotations 本地化
```

为了演示 `DataAnnotation` 错误消息的本地化，我们将以 `NewServiceRequestViewModel` 为例，更新 `VehicleName` 属性的 `Required` 数据注解属性，如清单 10-63 所示。

```
[Required(ErrorMessage = "Error_VehicleName_Message")]
[Display(Name ="Vehicle Name")]
public string VehicleName { get; set; }
清单 10-63.
带有 SharedResource 键的 Required 属性
```

分别在 `SharedResources.resx` 和 `SharedResources.es.resx` 文件中创建 `Error_VehicleName_Message` 键，如图 10-25 和图 10-26 所示。

![A448765_1_En_10_Fig26_HTML.jpg](img/A448765_1_En_10_Fig26_HTML.jpg)

图 10-26.

西班牙语资源文件中的车辆名称错误消息

![A448765_1_En_10_Fig25_HTML.jpg](img/A448765_1_En_10_Fig25_HTML.jpg)

图 10-25.

英语资源文件中的车辆名称错误消息

运行应用程序，并将区域性设置为 `es-US`，我们应该会看到如图 10-27 所示的验证错误消息。

![A448765_1_En_10_Fig27_HTML.jpg](img/A448765_1_En_10_Fig27_HTML.jpg)

图 10-27.

`en-US` 区域性下的错误消息显示

将区域性更改为西班牙语，我们应该会看到如图 10-28 所示的西班牙语错误消息。

![A448765_1_En_10_Fig28_HTML.jpg](img/A448765_1_En_10_Fig28_HTML.jpg)

图 10-28.

`es-MX` 区域性下的错误消息显示

我们可以使用 `IStringLocalizer<SharedResources>` 在控制器代码中访问本地化字符串。通常，我们使用 `IStringLocalizer` 处理普通的本地化字符串，使用 `IHtmlLocalizer` 处理 HTML 内容。由于在大多数情况下，我们只本地化字符串内容，因此 `IStringLocalizer` 是检索本地化内容最常用的选项。

类似地，我们可以使用 `IViewLocalizer` 从相应的视图资源文件中查找本地化内容。

## 练习 1

当客户的服务请求被管理员或服务工程师标记为“待客户审批”时，向客户发送一封电子邮件提醒。客户可以根据电子邮件通知登录应用程序并查看服务更新。

注意

此问题的解决方案可在本书附带的代码示例中找到。以管理员或服务工程师身份登录，将任意服务请求状态修改为“待客户审批”并保存。客户应收到如图所示的电子邮件。

![A448765_1_En_10_Fig29_HTML.jpg](img/A448765_1_En_10_Fig29_HTML.jpg)

图 10-29.

当客户的服务请求被标记为“待客户审批”时发送给客户的电子邮件提醒

## 练习 2

创建一个“搜索服务请求”页面，允许管理员和服务工程师根据电子邮件和请求日期搜索服务请求。所有搜索结果应以表格形式显示，管理员应看到所有结果，而服务工程师应看到与其关联的服务请求结果。每个服务请求结果都应有一个查看图标，点击该图标应将用户导航到服务请求详情页面（就像从仪表板操作一样）。

注意

此问题的解决方案可在本书附带的代码示例中找到。用于执行搜索的视图模型位于 `ServiceRequests` 区域的 `Models` 文件夹中。搜索服务请求的操作和相应的视图位于 `ServiceRequests` 区域的 `ServiceRequest` 控制器和视图中。左侧导航在 `Navigation.json` 文件中配置。搜索服务请求视图如图 10-30 所示。

![A448765_1_En_10_Fig30_HTML.jpg](img/A448765_1_En_10_Fig30_HTML.jpg)

图 10-30.

搜索服务请求视图

## 总结

本章首先介绍了数据输入表单的重要性，这类表单传统上被 Web 应用程序用于捕获与用户或特定事件相关的信息。在汽车服务中心应用的背景下，表单在建立客户、服务工程师和管理员之间的有效沟通渠道方面起着关键作用。我们定义了一个自定义工作流来管理客户、服务工程师和管理员之间服务请求的生命周期。

我们通过新的服务请求界面及其关联的详情界面实现了服务请求工作流，所有用户角色均可访问这些界面。在服务详情界面上实现了自定义逻辑，以限制对某些字段的更新访问（例如，服务工程师不能将服务请求分配给另一位服务工程师，客户在服务请求处于`PendingCustomerApproval`状态之前不能更改其状态）。

我们创建了一个对所有用户通用的仪表板视图，但该视图会根据用户角色显示不同的信息集。为了支持对 Azure 表存储的不同查询，我们使用`FindAllByQuery`方法扩展了`IRepository<T>`的实现，该方法主要由仪表板控制器使用，用于根据不同的条件获取不同的信息集。我们创建了一个通用的局部视图来显示服务请求列表，该视图在仪表板中用于向用户展示服务请求和最新的审计信息。我们还向管理员提供了每位服务工程师处理的活跃服务请求数量的统计数据。

我们学习了如何使用默认的 ASP.NET Core 的`DataAnnotation`属性执行验证。我们编写了自定义的`DataAnnotation`属性及其客户端验证函数和非侵入式适配器，以验证新服务的请求日期不能超过当前日期 90 天。我们实现了远程验证，如果用户在最近 90 天内曾收到服务拒绝，该验证将阻止用户提交新的服务请求。

为了支持多种语言和区域，我们扩展了汽车服务中心应用以支持本地化。我们将 ASC.Web 解决方案配置为支持美式英语和墨西哥西班牙语作为受支持的区域性。我们创建了共享的资源文件来维护英语和西班牙语文本。然后，我们创建了一个局部视图及其对应的操作，以便用户可以在应用程序中随时随地更新区域性。我们还学习了如何根据所选区域性从资源文件中本地化`DataAnnotation`验证错误消息。我们在仪表板和新服务请求视图上测试了本地化更改。