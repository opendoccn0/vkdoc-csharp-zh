# 7. 使用 Azure 表存储进行主数据管理

任何实际应用程序都会处理三种格式的数据：事务数据、批处理数据和主数据。事务数据是通过日常用户事务积累的数据，批处理数据来自不同的集成。主数据是经过微调的信息，将在给定的技术解决方案生态系统中被任何应用程序使用。通常，它是用于以下目的的参考数据：

*   主数据仅允许在关键业务功能中使用预定义的值集。

*   它将作为集成各种系统的通用参考点。

*   它通过维护数据完整性，帮助数据存储始终保持一致状态。

为任何应用程序设计主数据都应关注两个重要标准。第一个标准是主数据管理应支持轻松地包含或排除数据。最好设计一个系统管理员可以用来管理数据的用户界面。

第二个重要标准侧重于主数据操作的可扩展性和性能。由于此数据被生态系统中的众多应用程序广泛使用，因此会频繁查询以从存储中检索主数据；这些查询将导致重复的获取操作，因为相同的数据被一遍又一遍地检索。应实施良好的缓存机制来保存主数据，并且如果主数据被修改，则应使该缓存失效。对于汽车服务中心应用程序，我们将使用 `Azure Redis` 缓存在应用程序层保存主数据。

汽车服务中心依赖于某些数据类型，例如车辆类型、状态、车辆制造商和车辆型号。这些信息从应用程序上线第一天起就是必需的。在本章中，您将学习在汽车服务中心应用程序中管理主数据的关键概念。

## 在 Azure 表中管理主数据

汽车服务中心应用程序中的主数据将存储在两个表中：`MasterDataKey` 和 `MasterDataValue`。`MasterDataKey` 表存储所有键，例如 `State`、`County`、`Vehicle` 和 `Manufacturer`。`MasterDataValue` 存储相应键的所有值，例如 `State` 对应的 `California` 和 `Oregon`，以及 `County` 对应的 `Sacramento` 和 `Orange`。这两个表都存储在 Azure 表存储中，并通过工作单元模式（我们在第 4 章中使用过）进行访问。

首先，我们需要将 `IUnitOfWork` 依赖项添加到 `ASC.Web` 项目中。将 `ASC.DataAccess` 项目引用添加到 `ASC.Web` 项目中，如图 7-1 所示。

![A448765_1_En_7_Fig1_HTML.jpg](img/A448765_1_En_7_Fig1_HTML.jpg)

图 7-1.

将 `ASC.DataAccess` 项目引用添加到 `ASC.Web` 项目

将 `IUnitOfWork` 添加到 `Startup` 类的 `ConfigureServices` 方法中的 `IServiceCollection`，如清单 7-1 所示。我们从 `appsettings` 配置中传递默认连接字符串。

```
services.AddScoped(p => new UnitOfWork(Configuration.GetSection("ConnectionStrings:DefaultConnection").Value));
```

清单 7-1.
解析 `IUnitOfWork` 依赖项

注意

我们将 `IUnitOfWork` 依赖项解析为作用域（scoped）模式，因为我们希望在整个请求周期中拥有 `IUnitOfWork` 的单个实例。我们不能使用 `IUnitOfWork` 的单例（singleton）实例，因为它会在所有用户之间共享，并且单例实例会在提交和回滚事务中造成混乱。

我们必须将 `appsettings` 配置文件中 `ConnectionStrings` 部分的 `DefaultConnection` 更新为 `UseDevelopmentStorage=true;`，该设置指向本地 Azure 表存储。在后续章节中，我们会将其指向实际的 Azure 表存储连接字符串。

在 `ASC.Models` 项目的 `Models` 文件夹中创建两个实体，如清单 7-2 和 7-3 所示。`MasterDataKey` 是保存所有主数据键（例如 `State` 和 `County`）的实体。该实体的 `RowKey` 将使用 `Guid` 进行唯一标识，`PartitionKey` 将是键的名称。`MasterDataValue` 是保存主键值的实体。在这两个实体中，我们都有 `IsActive` 属性，可用于在业务操作中启用/禁用实体状态。最后，我们还有 `Name` 属性，用于保存实体的名称。

```
using ASC.Models.BaseTypes;
using System;
namespace ASC.Models.Models
{
public class MasterDataKey : BaseEntity, IAuditTracker
{
public MasterDataKey() { }
public MasterDataKey(string key)
{
this.RowKey = Guid.NewGuid().ToString();
this.PartitionKey = key;
}
public bool IsActive { get; set; }
public string Name { get; set; }
}
}
```

清单 7-2.
`MasterDataKey` 实体

```
using ASC.Models.BaseTypes;
using System;
namespace ASC.Models.Models
{
public class MasterDataValue : BaseEntity, IAuditTracker
{
public MasterDataValue() { }
public MasterDataValue(string masterDataPartitionKey, string value)
{
this.PartitionKey = masterDataPartitionKey;
this.RowKey = Guid.NewGuid().ToString();
}
public bool IsActive { get; set; }
public string Name { get; set; }
}
}
```

清单 7-3.
`MasterDataValue` 实体

正如你在第 4 章中所见，我们需要调用 `IRepository` 的 `CreateTableAsync` 方法在 Azure 表存储中创建表。从现在开始，为我们将要创建的所有实体调用 `CreateTableAsync` 方法过于繁琐。我们将通过更新 `ASC.Web` 项目中 `Startup` 类的 `Configure` 方法来自动化此过程。首先，我们需要将 `IUnitOfWork` 依赖项注入到 `Configure` 方法中。我们将遍历 `ASC.Models` 程序集中 `ASC.Models.Models` 命名空间的所有类型。对于每个模型，我们将通过 `反射` 创建一个 `Repository` 实例，并调用 `CreateTableAsync` 方法，如清单 7-4 所示，该方法将在 Azure 表存储中创建表。这样，当我们在 `ASC.Models.Models` 命名空间中添加新实体时，它们将自动在 Azure 存储中创建。

```
public async void Configure(IApplicationBuilder app,
IHostingEnvironment env,
ILoggerFactory loggerFactory,
IIdentitySeed storageSeed,
IMasterDataCacheOperations masterDataCacheOperations,
IUnitOfWork unitOfWork)
{
loggerFactory.AddConsole(Configuration.GetSection("Logging"));
loggerFactory.AddDebug();
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
app.UseDatabaseErrorPage();
app.UseBrowserLink();
}
else
{
app.UseExceptionHandler("/Home/Error");
}
app.UseSession();
app.UseStaticFiles();
app.UseIdentity();
app.UseGoogleAuthentication(new GoogleOptions()
{
ClientId = Configuration["Google:Identity:ClientId"],
ClientSecret = Configuration["Google:Identity:ClientSecret"]
});
app.UseMvc(routes =>
{
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
await storageSeed.Seed(app.ApplicationServices.GetService>(),
app.ApplicationServices.GetService>(),
app.ApplicationServices.GetService>());
var models = Assembly.Load(new AssemblyName("ASC.Models")).GetTypes().Where(type => type.Namespace == "ASC.Models.Models");
foreach (var model in models)
{
var repositoryInstance = Activator.CreateInstance(typeof(Repository).MakeGenericType(model), unitOfWork);
MethodInfo method = typeof(Repository).MakeGenericType(model).GetMethod("CreateTableAsync");
method.Invoke(repositoryInstance, new object[0]);
}
await masterDataCacheOperations.CreateMasterDataCacheAsync();
}
```

清单 7-4. 基于 `ASC.Models` 中的类型创建 Azure 表

我们将所有业务逻辑分离到一个不同的 .NET Core 类库中。创建一个名为 `ASC.Business` 的新 .NET Core 类库项目，如图 7-2 所示。

![A448765_1_En_7_Fig2_HTML.jpg](img/A448765_1_En_7_Fig2_HTML.jpg)

图 7-2. 创建一个名为 `ASC.Business` 的 .NET Core 类库

注意：在多层级架构中，Web 项目将调用业务类，业务类再内部调用工作单元操作。这种代码分离有助于在所有层实现代码重用。

在 `ASC.Business` 项目中创建一个名为 `Interfaces` 的文件夹。此文件夹将包含所有业务接口。在此文件夹中创建一个 `IMasterDataOperations` 接口，并在 `ASC.Business` 项目的根目录中创建其 `MasterDataOperations` 实现，如清单 7-5 和 7-6 所示。

```
using System;
using System.Collections.Generic;
using System.Text;
namespace ASC.Business.Interfaces
{
public interface IMasterDataOperations
{
}
}
```

清单 7-5. `IMasterDataOperations` 接口

```
using ASC.Business.Interfaces;
namespace ASC.Business
{
public class MasterDataOperations : IMasterDataOperations
{
}
}
```

清单 7-6. `MasterDataOperations` 类

项目的结构如图 7-3 所示。

![A448765_1_En_7_Fig3_HTML.jpg](img/A448765_1_En_7_Fig3_HTML.jpg)

图 7-3. `ASC.Business` 项目的逻辑结构

由于业务项目需要与 Azure 存储交互，我们需要将 `ASC.DataAccess` 和 `ASC.Models` 项目的引用添加到 `ASC.Business` 项目中，如图 7-4 所示。

![A448765_1_En_7_Fig4_HTML.jpg](img/A448765_1_En_7_Fig4_HTML.jpg)

图 7-4. 将 `ASC.DataAccess` 和 `ASC.Models` 项目引用添加到 `ASC.Business` 项目

我们将向 `MasterDataOperations` 添加实际实现，以支持对 `MasterDataKey` 和 `MasterDataValue` 的检索、添加和修改操作。`IMasterDataOperations` 如代码清单 7-7 所示。

```
using ASC.Models.Models;
using System.Collections.Generic;
using System.Threading.Tasks;
namespace ASC.Business.Interfaces
{
public interface IMasterDataOperations
{
Task> GetAllMasterKeysAsync();
Task> GetMaserKeyByNameAsync(string name);
Task InsertMasterKeyAsync(MasterDataKey key);
Task UpdateMasterKeyAsync(string orginalPartitionKey, MasterDataKey key);
Task> GetAllMasterValuesByKeyAsync(string key);
Task> GetAllMasterValuesAsync();
Task GetMasterValueByNameAsync(string key, string name);
Task InsertMasterValueAsync(MasterDataValue value);
Task UpdateMasterValueAsync(string originalPartitionKey, string originalRowKey, MasterDataValue value);
}
}
```

代码清单 7-7. 更新后的 `IMasterDataOperations` 接口

`MasterDataOperations` 如代码清单 7-8 所示。`MasterDataOperations` 包含所有可用于读取、创建和更新 `MasterDataKey` 和 `MasterDataValue` 实体的方法。该类使用一个通过构造函数依赖注入的 `IUnitOfWork` 实例。我们使用 `IUnitOfWork` 实例来获取仓库并对其执行所有操作。最后，我们将通过 `IUnitOfWork` 的 `CommitTransaction` 方法提交所有事务。

注意：有关工作单元的实现和使用细节，请参考第 4 章。`IUnitOfWork` 依赖项在 `ASC.Web` 项目中解析，并通过构造函数注入到 `MasterDataOperations` 中。

```
using System.Collections.Generic;
using ASC.Business.Interfaces;
using ASC.Models.Models;
using ASC.DataAccess.Interfaces;
using System.Threading.Tasks;
using System.Linq;

namespace ASC.Business
{
    public class MasterDataOperations : IMasterDataOperations
    {
        private readonly IUnitOfWork _unitOfWork;

        public MasterDataOperations(IUnitOfWork unitOfWork)
        {
            _unitOfWork = unitOfWork;
        }

        public async Task<List<MasterDataKey>> GetAllMasterKeysAsync()
        {
            var masterKeys = await _unitOfWork.Repository<MasterDataKey>().FindAllAsync();
            return masterKeys.ToList();
        }

        public async Task<List<MasterDataKey>> GetMaserKeyByNameAsync(string name)
        {
            var masterKeys = await _unitOfWork.Repository<MasterDataKey>().FindAllByPartitionKeyAsync(name);
            return masterKeys.ToList();
        }

        public async Task<bool> InsertMasterKeyAsync(MasterDataKey key)
        {
            using (_unitOfWork)
            {
                await _unitOfWork.Repository<MasterDataKey>().AddAsync(key);
                _unitOfWork.CommitTransaction();
                return true;
            }
        }

        public async Task<List<MasterDataValue>> GetAllMasterValuesByKeyAsync(string key)
        {
            var masterKeys = await _unitOfWork.Repository<MasterDataValue>().FindAllByPartitionKeyAsync(key);
            return masterKeys.ToList();
        }

        public async Task<MasterDataValue> GetMasterValueByNameAsync(string key, string name)
        {
            var masterValues = await _unitOfWork.Repository<MasterDataValue>().FindAsync(key, name);
            return masterValues;
        }

        public async Task<bool> InsertMasterValueAsync(MasterDataValue value)
        {
            using (_unitOfWork)
            {
                await _unitOfWork.Repository<MasterDataValue>().AddAsync(value);
                _unitOfWork.CommitTransaction();
                return true;
            }
        }

        public async Task<bool> UpdateMasterKeyAsync(string orginalPartitionKey, MasterDataKey key)
        {
            using (_unitOfWork)
            {
                var masterKey = await _unitOfWork.Repository<MasterDataKey>().FindAsync(orginalPartitionKey, key.RowKey);
                masterKey.IsActive = key.IsActive;
                masterKey.IsDeleted = key.IsDeleted;
                masterKey.Name = key.Name;
                await _unitOfWork.Repository<MasterDataKey>().UpdateAsync(masterKey);
                _unitOfWork.CommitTransaction();
                return true;
            }
        }

        public async Task<bool> UpdateMasterValueAsync(string originalPartitionKey, string originalRowKey, MasterDataValue value)
        {
            using (_unitOfWork)
            {
                var masterValue = await _unitOfWork.Repository<MasterDataValue>().FindAsync(originalPartitionKey, originalRowKey);
                masterValue.IsActive = value.IsActive;
                masterValue.IsDeleted = value.IsDeleted;
                masterValue.Name = value.Name;
                await _unitOfWork.Repository<MasterDataValue>().UpdateAsync(masterValue);
                _unitOfWork.CommitTransaction();
                return true;
            }
        }

        public async Task<List<MasterDataValue>> GetAllMasterValuesAsync()
        {
            var masterValues = await _unitOfWork.Repository<MasterDataValue>().FindAllAsync();
            return masterValues.ToList();
        }
    }
}
```

代码清单 7-8. 更新后的 `MasterDataOperations` 类

为了在 Web 项目中使用业务项目的方法，我们需要将 `ASC.Business` 的引用添加到 `ASC.Web` 项目中，如图 7-5 所示。

![A448765_1_En_7_Fig5_HTML.jpg](img/A448765_1_En_7_Fig5_HTML.jpg)

图 7-5. 将 `ASC.Business` 项目引用添加到 `ASC.Web` 项目

我们将通过在 `Startup` 类的 `ConfigureServices` 方法中将其添加到服务中来解析 `IMasterDataOperations` 依赖项，如代码清单 7-9 所示。

```
services.AddScoped<IMasterDataOperations, MasterDataOperations>();
```

代码清单 7-9. 解析 `IMasterDataOperations` 依赖项

现在，我们将在 `ASC.Web` 项目中创建两个页面，管理员可以通过这些页面管理 `MasterDataKey` 和 `MasterDataValue` 实体。首先，我们将创建一个名为 `MasterDataController` 的新控制器，如代码清单 7-10 所示，并通过控制器的构造函数注入 `IMasterDataOperations`。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
using ASC.Business.Interfaces;

namespace ASC.Web.Controllers
{
    [Authorize(Roles = "Admin")]
    public class MasterDataController : BaseController
    {
        private readonly IMasterDataOperations _masterData;

        public MasterDataController(IMasterDataOperations masterData)
        {
            _masterData = masterData;
        }
    }
}
```

代码清单 7-10. `MasterDataController`

我们将创建名为 `MasterKeysViewModel` 和 `MasterDataKeyViewModel` 的新视图模型，控制器和视图将使用它们来显示主密钥列表，并添加/更新新的/现有的主密钥。在 `ASC.Web` 项目的 `Models` 文件夹下创建一个名为 `MasterDataViewModels` 的文件夹，并将视图模型放置在如清单 7-11 所示的位置。

```
using ASC.Models.Models;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;

namespace ASC.Web.Models.MasterDataViewModels
{
    public class MasterKeysViewModel
    {
        public List<MasterDataKey> MasterKeys { get; set; }
        public MasterDataKeyViewModel MasterKeyInContext { get; set; }
        public bool IsEdit { get; set; }
    }
}
```

清单 7-11. `MasterKeysViewModel` 类

`MasterDataKeyViewModel` 如清单 7-12 所示。

```
using System.ComponentModel.DataAnnotations;
namespace ASC.Web.Models.MasterDataViewModels
{
public class MasterDataKeyViewModel
{
public string RowKey { get; set; }
public string PartitionKey { get; set; }
public bool IsActive { get; set; }
[Required]
public string Name { get; set; }
}
}
```

清单 7-12. `MasterDataKeyViewModel` 类

注意

我们使用 `AutoMapper` 将业务模型映射到我们的 Web 视图模型。`AutoMapper` 是一个对象到对象的映射器，它使用流畅的配置 API 来定义对象到对象的映射策略。

将 `AutoMapper` 和 `AutoMapper.Extensions.Microsoft.DependencyInjection` NuGet 包安装到 `ASC.Web` 项目，如图 7-6 和 7-7 所示。

![A448765_1_En_7_Fig7_HTML.jpg](img/A448765_1_En_7_Fig7_HTML.jpg)

图 7-7. 将 `AutoMapper.Extensions.Microsoft.DependencyInjection` NuGet 包安装到 `ASC.Web` 项目

![A448765_1_En_7_Fig6_HTML.jpg](img/A448765_1_En_7_Fig6_HTML.jpg)

图 7-6. 将 `AutoMapper` NuGet 包安装到 `ASC.Web` 项目

在 `Startup` 类的 `ConfigureServices` 方法中将 `AutoMapper` 添加到 ASP.NET Core 服务中，如清单 7-13 所示。

```
services.AddAutoMapper();
```

清单 7-13. 添加 `AutoMapper` 服务

我们通过 `MasterDataController` 的构造函数注入 `AutoMapper`，并在 GET 操作中将 `MasterDataKey` 列表映射到 `MasterDataKeyViewModel` 列表。在 POST 操作中，我们将 `MasterDataKeyViewModel` 映射到 `MasterDataKey` 并将其保存到 Azure 表存储。

在 `ASC.Web` 项目的 `Models` 文件夹中创建一个名为 `MappingProfile` 的类，该类将包含 `MasterDataKey` 和 `MasterDataKeyViewModel` 的 `AutoMapper` 映射，如清单 7-14 所示。

```
using ASC.Models.Models;
using ASC.Web.Models.MasterDataViewModels;
using AutoMapper;
namespace ASC.Web.Models
{
public class MappingProfile : Profile
{
public MappingProfile()
{
CreateMap();
CreateMap();
}
}
}
```

清单 7-14. `Automapper` 的 `MappingProfile` 类

用于管理主密钥的 GET 和 POST 操作如清单 7-15 所示。GET 操作获取所有主密钥，将 `MasterDataKey` 转换为 `MasterDataKeyViewModel`，并将模型传递给 `MasterKeys.cshtml`。POST 操作首先验证模型，然后根据 `IsEdit` 标志更新或插入主密钥。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
using ASC.Business.Interfaces;
using System.Threading.Tasks;
using ASC.Utilities;
using ASC.Models.Models;
using System.Collections.Generic;
using System.Linq;
using ASC.Web.Models.MasterDataViewModels;
using System;
using AutoMapper;
namespace ASC.Web.Controllers
{
[Authorize(Roles = "Admin")]
public class MasterDataController : BaseController
{
private readonly IMasterDataOperations _masterData;
private readonly IMapper _mapper;
public MasterDataController(IMasterDataOperations masterData, IMapper mapper)
{
_masterData = masterData;
_mapper = mapper;
}
[HttpGet]
public async Task MasterKeys()
{
var masterKeys = await _masterData.GetAllMasterKeysAsync();
var masterKeysViewModel = _mapper.Map, List>(masterKeys);
// 将所有主密钥保存在会话中
HttpContext.Session.SetSession("MasterKeys", masterKeysViewModel);
return View(new MasterKeysViewModel
{
MasterKeys = masterKeysViewModel == null ? null : masterKeysViewModel.ToList(),
IsEdit = false
});
}
[HttpPost]
[ValidateAntiForgeryToken]
public async Task MasterKeys(MasterKeysViewModel masterKeys)
{
masterKeys.MasterKeys = HttpContext.Session.GetSession>("MasterKeys");
if (!ModelState.IsValid)
{
return View(masterKeys);
}
var masterKey = _mapper.Map(masterKeys.MasterKeyInContext);
if (masterKeys.IsEdit)
{
// 更新主密钥
await _masterData.UpdateMasterKeyAsync(masterKeys.MasterKeyInContext.PartitionKey, masterKey);
}
else
{
// 插入主密钥
masterKey.RowKey = Guid.NewGuid().ToString();
masterKey.PartitionKey = masterKey.Name;
await _masterData.InsertMasterKeyAsync(masterKey);
}
return RedirectToAction("MasterKeys");
}
}
}
```

清单 7-15. 主密钥的 GET 和 POST 操作

在 `MasterKeys.cshtml` 中，管理员可以创建新的主密钥或编辑现有的主密钥。在 `Views` 文件夹中创建一个名为 `MasterData` 的文件夹，并将 `MasterKeys.cshtml` 放置在其中，如清单 7-16 所示。

定义了一个 HTML 表格，所有主密钥都被迭代并渲染在同一表格中。默认情况下，我们将在表格中显示 `RowKey`、名称、`IsActive` 和 `编辑` 操作列。如果没有可用的主密钥，则会在表格中显示“无记录”消息。视图的详细信息部分包含一个 `form` 标签，其中包含 `RowKey`、`PartitionKey`、`Name` 和 `Active` 标志所需的元素。默认情况下，我们不会让管理员更改主密钥的 `RowKey`。我们还在表单中维护隐藏字段，以标识操作类型（创建或更新）和 `PartitionKey` 等信息。

该视图还包含 JQuery 代码，主要用于通过初始化页面大小和长度选项来配置 `DataTable`。我们还设置了 `DataTable` 所需的样式。在 JQuery 代码中，我们默认隐藏 `IsActive` 列，因为我们不会为 `IsActive` 列显示布尔标志；相反，我们将显示绿色勾选或红色叉号。`PartitionKey` 列也默认隐藏。

我们还将处理 `JQuery` 中的重置按钮功能，用户可以通过该功能放弃更改。最后，处理编辑点击事件，在该事件中，我们将使用处于编辑模式的主密钥的信息填充详细信息部分。`JQuery` 代码还用于填充 `RowKey` 和 `PartitionKey` 隐藏字段，`POST` 操作使用这些字段来标识正在编辑的实体。

```
@model ASC.Web.Models.MasterDataViewModels.MasterKeysViewModel
@{
Layout = "_SecureLayout";
}

主密钥

@if (Model.MasterKeys != null)
{
@* 显示主密钥列表 *@

行键
分区键
名称
是否激活
是否激活
编辑

@foreach (var masterKey in Model.MasterKeys)
{

@masterKey.RowKey
@masterKey.PartitionKey
@masterKey.Name
@masterKey.IsActive

mode_edit

}

}
else
{
@* 如果没有记录，则显示无记录消息 *@

无服务工程师！！！

未找到主密钥，请向系统添加主密钥。

}

@* 详细信息部分 *@

主密钥详情

是否激活

创建
send

重置



@section Scripts{

$(document).ready(function () {
// 初始化 DataTable 以显示工程师列表
var table = $('#tblMasterKeys').DataTable({
'pageLength': 3,
// 每页显示的记录数
'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, '全部']]
});
// 设置 DataTable 样式及下拉菜单中显示的记录数
$('#tblMasterKeys').css("width", "100%");
$('select[name="tblMasterKeys_length"]').material_select();
// 获取列 API 对象
var partitionKeyColumn = table.column(1);
partitionKeyColumn.visible(false);
var isActiveColumn = table.column(3);
isActiveColumn.visible(false);
// 处理重置功能
$(document).on("click", ".reset", function () {
$('#formMasterKey')[0].reset();
$('.btnSubmit').text('创建');
$('#IsEdit').val('False');
});
// 点击编辑图标时，用服务工程师的详细信息填充详情部分
$(document).on('click', '.edit', function () {
var user = $('#tblMasterKeys').DataTable().row($(this).parents('tr')).data();
$('#IsEdit').val('True');
// 映射行键
$('#MasterKeyInContext_RowKey').val(user[0]);
$('#Input_MasterKey_RowKey').val(user[0]);
// 映射分区键
$('#MasterKeyInContext_PartitionKey').val(user[1]);
// 映射名称
$('#MasterKeyInContext_Name').val(user[2]);
$('#MasterKeyInContext_Name').addClass('valid');
// 映射 IsActive
$('#MasterKeyInContext_IsActive').prop('checked', user[3] === 'True' ? true : false);
$('.btnSubmit').text('保存');
Materialize.updateTextFields();
});
});

}
```

清单 7-16. 包含 `JQuery` 代码的主密钥视图

修改 `SecureLayout` 以支持导航到 `MasterKeys` 视图，如清单 7-17 所示。

```
主数据 perm_data_setting

主密钥 data_usage

主值 settings_system_daydream
```

清单 7-17. 左侧导航中的主密钥菜单项

运行应用程序并以管理员身份登录。您应该会在左侧导航菜单中看到“主数据”部分，如图 7-8 所示。

![A448765_1_En_7_Fig8_HTML.jpg](img/A448765_1_En_7_Fig8_HTML.jpg)

图 7-8. 左侧导航菜单中的主数据部分

单击“主密钥”菜单项。您应该会看到主密钥视图，如图 7-9 所示。

![A448765_1_En_7_Fig9_HTML.jpg](img/A448765_1_En_7_Fig9_HTML.jpg)

图 7-9. 主密钥页面

输入一个主密钥值（例如 `Status`），将“Is Active”设置为 `True`，然后单击“创建”。我们将在 `Azure` 存储中创建一个主密钥，并且网格将更新，如图 7-10 所示。

![A448765_1_En_7_Fig10_HTML.jpg](img/A448765_1_En_7_Fig10_HTML.jpg)

图 7-10. 主密钥表中新添加的主密钥

单击“编辑”图标。将主密钥名称的值从 `Status` 更改为其他任意值，然后单击“保存”，如图 7-11 所示。

![A448765_1_En_7_Fig11_HTML.jpg](img/A448765_1_En_7_Fig11_HTML.jpg)

图 7-11. 对主密钥的编辑操作

主密钥将在 `Azure` 存储中更新，并且主密钥网格将更新，如图 7-12 所示。

![A448765_1_En_7_Fig12_HTML.jpg](img/A448765_1_En_7_Fig12_HTML.jpg)

图 7-12. 对主密钥的编辑操作

如果我们查看 `Azure` 存储，将会看到更新后的值，如图 7-13 所示。

![A448765_1_En_7_Fig13_HTML.jpg](img/A448765_1_En_7_Fig13_HTML.jpg)

图 7-13. 使用新值更新的 `MasterDataKey` 表

因为我们在 `MasterDataKey` 实体上启用了 `IAuditTracker`，所以我们应该会看到主密钥的审计条目，如图 7-14 所示。

![A448765_1_En_7_Fig14_HTML.jpg](img/A448765_1_En_7_Fig14_HTML.jpg)

图 7-14. `MasterDataKeyAudit` 记录

注意：要了解有关实现 `IAuditTracker` 的更多信息，请参阅第 4 章的“通过快照审计数据”部分。

现在，我们将创建一个页面来管理给定主密钥的主值。首先，我们将在 `ASC.Web` 项目的 `MasterDataViewModels` 文件夹中创建名为 `MasterValuesViewModel` 和 `MasterDataValueViewModel` 的新视图模型。控制器和视图都将使用这些视图模型来显示基于主密钥的主值列表，并添加/更新新的/现有的主值。

`MasterDataValueViewModel` 如清单 7-18 所示。

```
using System.ComponentModel.DataAnnotations;

namespace ASC.Web.Models.MasterDataViewModels

{

public class MasterDataValueViewModel

{

public string RowKey { get; set; }

[Required]

[Display(Name = "分区键")]

public string PartitionKey { get; set; }

public bool IsActive { get; set; }

[Required]

public string Name { get; set; }

}

}
```

清单 7-18. `MasterDataValueViewModel` 类

类似地，`MasterValuesViewModel` 如清单 7-19 所示。

```
using System.Collections.Generic;

namespace ASC.Web.Models.MasterDataViewModels

{

public class MasterValuesViewModel

{

public List MasterValues { get; set; }

public MasterDataValueViewModel MasterValueInContext { get; set; }

}

}
```

public bool IsEdit { get; set; }

}

}

清单 7-19.

`MasterValuesViewModel` 类

```

我们需要为 `MasterDataValueViewModel` 到 `MasterDataValue` 业务模型创建必要的 `AutoMapper` 映射，以支持从页面到业务方法的数据转换。在 `MappingProfile` 类中添加映射，如清单 7-20 所示。

```

using ASC.Models.Models;

using ASC.Web.Models.MasterDataViewModels;

using AutoMapper;

namespace ASC.Web.Models

{

public class MappingProfile : Profile

{

public MappingProfile()

{

CreateMap();

CreateMap();

CreateMap();

CreateMap();

}

}

}

清单 7-20.

更新后的 `AutoMapper` 的 `MappingProfile` 类

```

注意

我们将采用不同的方法来显示和修改与主值相关的数据。我们将使用基于 AJAX 的 JSON 数据，根据选定的主密钥将主值绑定到 `DataTable`。

为了支持基于 AJAX 的 JSON 数据，我们需要两个操作。第一个操作是使用 `select` 标签渲染包含所有主密钥的视图。在 `select` 标签中选择一个主密钥后，我们需要向服务器发出 AJAX 调用，以获取与该主密钥关联的所有相关主值。第二个操作用于根据主密钥获取主值，如清单 7-21 所示。

```

[HttpGet]

public async Task MasterValues()

{

// 获取所有主密钥并将其保存在 ViewBag 中，用于 Select 标签

ViewBag.MasterKeys = await _masterData.GetAllMasterKeysAsync();

return View(new MasterValuesViewModel

{

MasterValues = new List(),

IsEdit = false

});

}

[HttpGet]

public async Task MasterValuesByKey(string key)

{

// 根据主密钥获取主值。

return Json(new { data = await _masterData.GetAllMasterValuesByKeyAsync(key) });

}

清单 7-21.

主值的操作方法

```

注意

默认情况下，ASP.NET Core MVC 使用驼峰命名法序列化 JSON 数据。要防止这种情况，我们需要在 `Startup` 类的 `ConfigureServices` 方法中向 MVC 添加以下配置：

`Services.AddMc().AddJsonOptions( options => options.SerializerSettings.ContractResolver = newDefaultContactResolver ());`

主值的 POST 操作是一个简单的操作，类似于主密钥的 POST 操作，如清单 7-22 所示。POST 操作将首先验证 `ModelState`，如果验证通过，它将根据从用户界面传递的 `IsEdit` 标志执行更新或插入操作。最后，它将向用户界面返回一个 JSON `true` 响应。



```

[HttpPost]

[ValidateAntiForgeryToken]

public async Task MasterValues(bool isEdit, MasterDataValueViewModel masterValue)

{

if (!ModelState.IsValid)

{

return Json("Error");

}

var masterDataValue = _mapper.Map(masterValue);

if (isEdit)

{

// 更新主数据值

await _masterData.UpdateMasterValueAsync(masterDataValue.PartitionKey, masterDataValue.RowKey, masterDataValue);

}

else

{

// 插入主数据值

masterDataValue.RowKey = Guid.NewGuid().ToString();

await _masterData.InsertMasterValueAsync(masterDataValue);

}

return Json(true);

}

清单 7-22.

主数据值的 POST 操作

```

现在我们将创建主数据值的视图，如清单 7-23 所示。该视图将包含两个部分。顶部部分将包含一个 `select` 标签，其中填充了来自 `ViewBag` 数据的所有主键。此部分还包含一个空的 `Table` 标签，该标签将根据所选的主键填充主数据值。

视图的底部部分是一个典型的详细信息部分。此详细信息部分将根据在表格顶部部分进行的编辑操作进行填充。详细信息部分还包含一个用于 `PartitionKey` 的 `select` 标签，该标签同样预先填充了来自 `ViewBag` 数据的所有主键。这用于在创建时将特定的主数据值与主键关联起来。用户可以在此部分对特定的主数据值执行插入或更新操作。

在编辑操作期间，用户无法修改与主数据值关联的 `RowKey` 和 `PartitionKey`。在插入操作中，用户无法输入 `RowKey`，因为它会使用唯一的 GUID 自动生成，但用户可以选择一个 `PartitionKey` 来关联即将创建的新主数据值。

```

@model ASC.Web.Models.MasterDataViewModels.MasterValuesViewModel

@{

Layout = "_SecureLayout";

}

主数据值

--请选择--

分区键

@* 显示主数据值列表 *@

行键

分区键

名称

是否启用

编辑

@* 详细信息部分 *@

主数据值详情

--请选择--

分区键

是否启用

创建

发送

重置

清单 7-23.

主数据值视图

为了支持主数据值视图，我们在视图中编写了 JQuery 代码，如清单 7-24 所示。该脚本包含以下主要概念：

*   **防伪造请求验证**：默认情况下，ASP.NET MVC Core 会创建一个请求验证令牌并将其放置在 HTML 中。此令牌应随所有 POST 请求发送到服务器，以验证请求是否被伪造。对于普通的 POST 操作，此安全流程会无缝进行，因为服务器默认会发布隐藏字段。但对于 AJAX POST 操作，我们需要显式获取隐藏字段值并将其传递到请求标头中。这是通过使用 `$.ajaxSetup` 方法设置 AJAX 请求的默认值来实现的。
*   **初始化 DataTable**：主数据值界面的 `DataTable` 将基于对 `MasterValuesByKey` 操作的 AJAX 请求响应中发送的数据。我们通过指定必要的 AJAX 端点和操作类型（本例中为 GET）来初始化 `DataTable`。然后，我们配置页面长度和每页记录数的设置。我们定义需要在 `DataTable` 中显示的列。最后，我们为“是否启用”和“操作”列定义自定义渲染函数。
*   **样式**：我们为 Material CSS 的 `Dropdown` 和 `DataTable` 设置基本样式。
*   **重置**：此函数重置详细信息部分中的所有控件，并启用 `PartitionKey select` 标签，以便用户可以继续创建新的主数据值。
*   **编辑**：每当用户单击 `DataTable` 中任何主数据值记录的编辑图标时，都会调用此函数。此函数使用作为编辑操作上下文的记录的详细信息来填充详细信息部分。它还会设置隐藏字段，例如 `RowKey`，这些字段将在 POST 操作用于标识正在编辑的主数据值记录。
*   **主键选择变更**：每当用户在 `select` 标签中更改主键选项时，都会触发此事件。此事件将通过向 `MasterValuesByKey` 操作发出 AJAX 调用（携带所选主键）来从 Azure 存储重新加载主数据值 `DataTable`。
*   **提交**：每当用户单击详细信息部分中的“保存/创建”按钮时，都会触发此函数。它将创建一个主数据值（正在创建或修改）的 JQuery 对象，并通过 AJAX 调用将其发送到 `MasterValues` POST 操作。POST 操作成功后，将使用主键 `select` 标签中的选定选项重新加载主数据值 `DataTable`。

注意

我们需要以下代码来对选择列表触发强制验证。这是 Material 选择列表的一个已知变通方法。

`$("select[required]").css({ display: "block", position: 'absolute', visibility: 'hidden' });`

```
@section Scripts{
```

```javascript
$(document).ready(function () {
// 需要传递验证令牌以通过防伪请求验证
var token = $('input[type=hidden][name=__RequestVerificationToken]', document).val();
$.ajaxSetup({
// 禁用 AJAX 响应的缓存
cache: false,
headers: { 'RequestVerificationToken': token }
});
// 初始化 DataTable 以显示主值列表
var table = $('#tblMasterValues').DataTable({
// 通过 AJAX 调用从服务器获取主值
'ajax': {
'url': '@Url.Action("MasterValuesByKey", "MasterData")',
'type': 'GET'
},
'pageLength': 3,
// 每页显示的记录数
'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, '全部']],
// 设置列
'columns': [
{ 'data': 'RowKey' },
{ 'data': 'PartitionKey' },
{ 'data': 'Name' },
{ 'data': 'IsActive' },
{ 'data': 'Actions', }
],
// 设置自定义列定义并定义其渲染 HTML。
"aoColumnDefs": [
{
"aTargets": [3],
"mData": "IsActive",
"mRender": function (data, type, full) {
if (data === true)
return '';
else
return '';
}
},
{
"aTargets": [4],
"mData": "Actions",
"mRender": function (data, type, full) {
return 'mode_edit';
}
}
]
});
// 设置 DataTable 的样式以及下拉菜单中显示的记录数
$('#tblMasterValues').css("width", "100%");
$('select[name="tblMasterValues_length"]').material_select();
$("select[required]").css({ display: "block", position: 'absolute', visibility: 'hidden' });
// 初始化主键选择器
$('select').material_select();
// 处理重置功能
$(document).on("click", ".reset", function () {
$('#formMasterValue')[0].reset();
$('.btnSubmit').text('创建');
$('#IsEdit').val('False');
// 移除分区键的禁用属性
$('#Select_MasterValueInContext_PartitionKey').material_select('destroy');
$('#Select_MasterValueInContext_PartitionKey').removeAttr('disabled');
$('#Select_MasterValueInContext_PartitionKey').material_select();
// 移除验证错误消息。
$('.validation-summary-valid').find("ul").html('');
});
// 点击编辑图标时，用服务工程师的详细信息填充详情部分
$(document).on('click', '.edit', function () {
var user = $('#tblMasterValues').DataTable().row($(this).parents('tr')).data();
$('#IsEdit').val('True');
// 映射行键
$('#MasterValueInContext_RowKey').val(user["RowKey"]);
$('#Input_MasterKey_RowKey').val(user["RowKey"]);
// 映射分区键
$('#MasterValueInContext_PartitionKey').val(user["PartitionKey"]);
// 设置分区键下拉菜单并重新初始化 Material Select
$('#Select_MasterValueInContext_PartitionKey').material_select('destroy');
$('#Select_MasterValueInContext_PartitionKey option:contains(' + user['PartitionKey'] + ')').prop('selected', true);
$('#Select_MasterValueInContext_PartitionKey').attr('disabled', 'disabled');
$('#Select_MasterValueInContext_PartitionKey').material_select();
// 为已禁用的下拉列表移除 valid 类
$('.select-wrapper').removeClass('valid');
// 映射名称
$('#MasterValueInContext_Name').val(user["Name"]);
$('#MasterValueInContext_Name').addClass('valid');
// 映射 IsActive
$('#MasterValueInContext_IsActive').prop('checked', user["IsActive"] === true ? true : false);
$('.btnSubmit').text('保存');
Materialize.updateTextFields();
});
// 下拉菜单变更事件
$(document).on('change', '#ddlMasterKeys', function () {
table.ajax.url('@Url.Action("MasterValuesByKey","MasterData")' + '?key=' + $('#ddlMasterKeys option:selected').text());
table.ajax.reload();
});
// 保存/创建按钮点击事件
$(document).on('click', '.btnSubmit', function () {
var form = $("#formMasterValue");
if ($(form).valid()) {
// 创建 POST 对象
var masterData = new Object();
masterData.Name = $('#MasterValueInContext_Name').val();
masterData.PartitionKey = $('#Select_MasterValueInContext_PartitionKey option:selected').text();
masterData.IsActive = $('#MasterValueInContext_IsActive').is(':checked');
if ($('#IsEdit').val())
masterData.RowKey = $('#MasterValueInContext_RowKey').val();
// 将数据 POST 到服务器
$.post('@Url.Action("MasterValues", "MasterData")',
{ masterValue: masterData, isEdit: $('#IsEdit').val() },
function (data, status, xhr) {
table.ajax.url('@Url.Action("MasterValuesByKey","MasterData")' + '?key=' + $('#ddlMasterKeys option:selected').text());
table.ajax.reload();
});
// 重置表单
$('.reset').click();
// 为 materialize CSS 下拉菜单移除 valid 类，否则会出现 CSS 变形
$('.select-wrapper').removeClass('valid');
}
});
});
```

清单 7-24. 主值视图上的 JQuery 代码

运行应用程序，并通过点击左侧导航菜单选项导航到主值屏幕，如图 7-15 所示。

![A448765_1_En_7_Fig15_HTML.jpg](img/A448765_1_En_7_Fig15_HTML.jpg)

图 7-15. 主值屏幕

如图 7-16 所示，在详情部分输入数据，然后点击创建。类似地，添加其他值，例如 `InProgress` 和 `Completed`。

![A448765_1_En_7_Fig16_HTML.jpg](img/A448765_1_En_7_Fig16_HTML.jpg)

图 7-16. 创建新的主值

在主值部分的主键选择标签中选择状态。所有新添加的值应显示在表格中，如图 7-17 所示。

![A448765_1_En_7_Fig17_HTML.jpg](img/A448765_1_En_7_Fig17_HTML.jpg)

图 7-17. 主值部分

点击 `Pending` 值的编辑图标。相应的详细信息应显示在详情部分，如图 7-18 所示。

![A448765_1_En_7_Fig18_HTML.jpg](img/A448765_1_En_7_Fig18_HTML.jpg)

图 7-18. 对主值进行编辑操作

将 `Pending` 值更新为 `OnHold`，然后点击保存。该值应被更新，并且表格应被刷新，如图 7-19 所示。

![A448765_1_En_7_Fig19_HTML.jpg](img/A448765_1_En_7_Fig19_HTML.jpg)

图 7-19. 主值表格中显示的已更新主值

类似地，我们可以向任何主键添加值。图 7-20 显示了与 `County` 键关联的值。

![A448765_1_En_7_Fig20_HTML.jpg](img/A448765_1_En_7_Fig20_HTML.jpg)

图 7-20. 显示 `County` 键值的主值表格

## 从 Excel 将主数据导入 Azure 表

在上一节中，您了解了管理员如何使用自定义构建的网页来管理主数据。这些页面对于日常管理主数据非常有用，但对于需要将大量主数据迁移到存储的初始数据设置，它们可能帮助不大。通常，管理员使用 Excel 或 CSV 表格来管理这些静态数据，几乎所有现代应用程序都提供处理来自 Excel 或其他文件类型的数据并进行存储的功能。在本节中，我们将构建一个简单的 Excel 解析器，管理员可以通过它一次性将主数据上传到 Azure 存储。

准备一个 Excel 工作簿，如图 7-21 所示，用于保存主数据。第一列包含主键，第二列包含主值。第三列包含一个布尔值，用于标记 `IsActive` 的值。

![A448765_1_En_7_Fig21_HTML.jpg](img/A448765_1_En_7_Fig21_HTML.jpg)

图 7-21. Excel 中的主值

我们将首先为管理员创建一个将 Excel 文件上传到汽车服务中心应用程序的机制。上传后，整个数据集将加载到内存中，进行进一步处理，最后上传到 Azure 存储。

> **注意**
> 将以下用于打开文件上传对话框的图片粘贴到 `wwwroot` 下的 `Images` 文件夹中。

![A448765_1_En_7_Figa_HTML.jpg](img/A448765_1_En_7_Figa_HTML.jpg)

我们将修改 `MasterValues.cshtml` 以支持 Excel 上传。首先，我们将添加 Excel 图标，如清单 7-25 所示。

```
主值

--选择--

分区键

@* 显示主值列表 *@

行键
分区键
名称
是否激活
编辑
```

清单 7-25. 主值视图上的 Excel 图标

点击 Excel 图标后，我们将打开一个包含文件输入标签的 Materialize CSS 模态对话框。清单 7-26 显示了模态弹出窗口的设计，其中我们有一个输入文件类型标签和一个位于 `form` 标签内的按钮，我们将使用该按钮将文件发布到 `MasterDataController` 的 `UploadExcel` 操作（我们将在本节后面编写 `UploadExcel` 操作的代码）。我们将使用 JQuery 将文件 POST 到服务器。模态弹出窗口还包含一个用于显示所有错误的 `div`；默认情况下，此 `div` 是隐藏的。根据文件上传的成功或失败，我们将切换此 `div` 的可见性。模态弹出窗口还包含一个用于显示进度条的 `div`，该进度条将显示 Excel 文件处理的进度。

```
上传 Excel
上传包含所有主值的 Excel 文件。

文件

上传
发送
```

清单 7-26. 用于 Excel 文件上传的模态弹出窗口

最后，通过初始化模态框，将模态弹出窗口与 Excel 图标关联起来。将清单 7-27 中的代码放在文档 `ready` 函数内的 JQuery 代码中。

```javascript
// .modal-trigger 的 "href" 属性必须指定要触发的模态框 ID
$('.modal').modal();
```

清单 7-27. 初始化模态弹出窗口

运行应用程序并导航到主值视图。您应该会看到图 7-22 中所示的 Excel 图标。

![A448765_1_En_7_Fig22_HTML.jpg](img/A448765_1_En_7_Fig22_HTML.jpg)

图 7-22. 主值视图上的 Excel 图标

点击 Excel 图标。将打开一个模态弹出窗口，如图 7-23 所示。

![A448765_1_En_7_Fig23_HTML.jpg](img/A448765_1_En_7_Fig23_HTML.jpg)

图 7-23. 用于上传 Excel 文件的模态弹出窗口

我们将扩展业务组件以支持批量插入/更新操作。将 `UploadBulkMasterData` 方法添加到 `IMasterDataOperations` 接口，如清单 7-28 所示。

```csharp
Task UploadBulkMasterData(List values);
```

清单 7-28. 更新后的 `IMasterDataOperations` 接口

在 `MasterDataOperations` 类中创建 `UploadBulkMasterData` 的实现，如清单 7-29 所示。我们将遍历所有主值。对于每个值，我们首先检查与该主值关联的主键是否存在于存储中。如果不存在，我们将创建主键。对于主值也遵循相同的过程；我们将首先检查主值是否存在于存储中，如果不存在，我们将在存储中创建主值。

```csharp
public async Task UploadBulkMasterData(List values)
{
using (_unitOfWork)
{
foreach (var value in values)
{
// 查找，如果为空则插入 MasterKey
var masterKey = await GetMaserKeyByNameAsync(value.PartitionKey);
if (!masterKey.Any())
{
await _unitOfWork.Repository().AddAsync(new MasterDataKey()
{
Name = value.PartitionKey,
RowKey = Guid.NewGuid().ToString(),
PartitionKey = value.PartitionKey
});
}
// 查找，如果为空则插入 MasterValue
var masterValuesByKey = await GetAllMasterValuesByKeyAsync(value.PartitionKey);
var masterValue = masterValuesByKey.FirstOrDefault(p => p.Name == value.Name);
if (masterValue == null)
{
await _unitOfWork.Repository().AddAsync(value);
}
else
{
masterValue.IsActive = value.IsActive;
masterValue.IsDeleted = value.IsDeleted;
masterValue.Name = value.Name;
await _unitOfWork.Repository().UpdateAsync(masterValue);
}
}
_unitOfWork.CommitTransaction();
return true;
}
}
```

清单 7-29. `UploadBulkMasterData` 方法

现在，我们将设置控制器操作来处理上传的 Excel 文件。ASP.NET Core 没有内置支持来处理 Excel 文件。为了实现 Excel 文件解析，我们将使用 `EPPlus.Core` NuGet 包，这是一个开源库，支持在 .NET Core 应用程序中进行 Excel 解析。将 `EPPlus.Core` 包引用添加到 `ASC.Web` 项目，如图 7-24 所示。

![A448765_1_En_7_Fig24_HTML.jpg](img/A448765_1_En_7_Fig24_HTML.jpg)

图 7-24.

将 `EPPlus.Core` NuGet 包安装到 `ASC.Web` 项目。

**注意**

`EPPlus.Core` 是 EPPlus 库到 .NET Core 的非官方移植版本（请参阅 [`https://www.nuget.org/packages/EPPlus/`](https://www.nuget.org/packages/EPPlus/) ）。

在 `MasterDataController` 中创建一个私有方法，用于解析 Excel 文件，如清单 7-30 所示。此私有方法将返回一个已处理的 `MasterDataValue` 对象列表给调用者（调用者将是一个 `Action` 方法）。`ParseMasterDataExcel` 会将 Excel 文件读入 `MemoryStream`，然后根据 `MemoryStream` 创建一个 `EPPlus ExcelPackage` 对象。接着，它遍历 Excel 工作表的所有行，创建一个 `MasterDataValues` 列表，并将该列表返回给调用者。

```csharp
private async Task<List<MasterDataValue>> ParseMasterDataExcel(IFormFile excelFile)
{
    var masterValueList = new List<MasterDataValue>();
    using (var memoryStream = new MemoryStream())
    {
        // 从 Excel 文件获取 MemoryStream
        await excelFile.CopyToAsync(memoryStream);
        // 从 MemoryStream 创建 ExcelPackage 对象
        using (ExcelPackage package = new ExcelPackage(memoryStream))
        {
            // 从工作簿中获取第一个 Excel 工作表
            ExcelWorksheet worksheet = package.Workbook.Worksheets[1];
            int rowCount = worksheet.Dimension.Rows;
            // 遍历所有行并创建 MasterDataValue 列表
            // 忽略第一行，因为它是标题行
            for (int row = 2; row <= rowCount; row++)
            {
                var masterDataValue = new MasterDataValue();
                masterDataValue.RowKey = Guid.NewGuid().ToString();
                masterDataValue.PartitionKey = worksheet.Cells[row, 1].Value.ToString();
                masterDataValue.Name = worksheet.Cells[row, 2].Value.ToString();
                masterDataValue.IsActive = Boolean.Parse(worksheet.Cells[row, 3].Value.ToString());
                masterValueList.Add(masterDataValue);
            }
        }
    }
    return masterValueList;
}
```

清单 7-30. `ParseMasterDataExcel` 方法

**注意**

Excel 解析逻辑可以设计得更加通用，以支持任何形式的 Excel 文件。但这样的代码会偏离我们的需求范围，因此我避免创建通用的 Excel 文件解析组件。

现在，我们将创建 POST 动作，页面将通过该动作上传 Excel 文件，如代码清单 7-31 所示。`UploadExcel` 动作会读取从 `Request.Form.Files` 集合中上传的所有文件。然后，它会验证这些文件，确保至少有一个文件且其长度大于零。如果验证通过，则使用 `EPPlus ExcelPackage` 解析 Excel 文件（如代码清单 7-30 中的私有方法所示）。

成功解析 Excel 文件后，我们会将主数据值列表传递给 `MasterDataOperations` 业务组件的 `UploadBulkMasterData` 方法。存储所有键和值后，我们将以 JSON 消息的形式返回结果。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> UploadExcel()
{
    var files = Request.Form.Files;
    // 验证
    if (!files.Any())
    {
        return Json( new { Error = true, Text = "请上传一个文件" });
    }
    var excelFile = files.First();
    if(excelFile.Length <= 0)
    {
        return Json(new { Error = true, Text = "请上传一个文件" });
    }
    // 解析 Excel 数据
    var masterData = await ParseMasterDataExcel(excelFile);
    var result = await _masterData.UploadBulkMasterData(masterData);
    return Json(new { Success = result });
}
```

代码清单 7-31. `UploadExcel` 动作

`UploadExcel` POST 动作通过使用 JQuery AJAX POST 操作从 `MasterValues` 视图中调用，如代码清单 7-32 所示。JQuery 的 click 函数处理来自输入文件标签的所有文件，并创建一个 `FormData` 对象。然后，它显示进度条，并向 `UploadExcel` 动作发起 AJAX POST 调用。AJAX 调用成功后，页面将刷新；如果失败，错误消息将显示在弹出窗口中。

```javascript
// Excel 上传
$(document).on('click', '.btnUpload', function () {
    // 从输入文件标签获取所有文件
    var fileUpload = $("#files").get(0);
    var files = fileUpload.files;
    var data = new FormData();
    // 处理文件并创建 FormData 对象
    $.each(files, function (i) {
        data.append(files[i].name, files[i]);
    });
    // 显示进度条
    $(".progress").removeClass("hide");
    $.ajax({
        type: "POST",
        url: "/MasterData/UploadExcel",
        contentType: false,
        processData: false,
        data: data,
        success: function (message) {
            // 隐藏进度条
            $(".progress").addClass("hide");
            if (message.Success) {
                // 成功后重新加载页面
                window.location.reload();
            }
            if (message.Error) {
                // 显示错误
                $(".divErrors").removeClass("hide");
                $(".errors").html("");
                $(".errors").html(message.Text);
            }
        },
        error: function () { }
    });
});
```

代码清单 7-32. 将 Excel 文件 POST 到 `UploadExcel` 动作的 JQuery 代码

运行应用程序并导航到 `MasterValues` 动作。点击 Excel 图标，然后在不选择任何文件的情况下点击“提交”。您应该会看到弹出窗口中显示的错误消息，如图 7-25 所示。

![A448765_1_En_7_Fig25_HTML.jpg](img/A448765_1_En_7_Fig25_HTML.jpg)

图 7-25. 上传 Excel 对话框中的验证错误

现在，选择我们在本节开头创建的 Excel 文件，然后点击“上传”。将显示一个显示上传状态的进度条，如图 7-26 所示。

![A448765_1_En_7_Fig26_HTML.jpg](img/A448765_1_En_7_Fig26_HTML.jpg)

图 7-26. Excel 文件处理期间显示进度条

上传操作成功后，页面将重新加载，我们应该会在 Azure 存储的 `MasterDataKey` 和 `MasterDataValue` 表中看到所有实体，如图 7-27 和 7-28 所示。

![A448765_1_En_7_Fig28_HTML.jpg](img/A448765_1_En_7_Fig28_HTML.jpg)

图 7-28. 通过 Excel 文件上传的主键

![A448765_1_En_7_Fig27_HTML.jpg](img/A448765_1_En_7_Fig27_HTML.jpg)

图 7-27. 通过 Excel 文件上传的主值

**注意**

对于汽车服务中心应用程序，我们使用了简单的逻辑来维护主数据。在大型应用程序中，此管理逻辑可能会根据业务需求和操作而有所不同。

## 启用 Redis 内存缓存

任何应用对主数据最频繁的操作都是 GET 操作（从数据存储中获取主数据并在应用中使用）。如果同一主数据在应用的多个地方被使用，此操作可能会变得冗余。在这些场景下，使用缓存可以通过将主数据存储在服务器内存中，而不是为每个请求从数据库、存储或服务等外部资源获取数据，从而提高应用的性能。

注意：缓存可用于多种目的，不仅限于存储主数据，还可以用于存储会话。将会话存储在缓存中，而不是存储在服务器的内存中，可以为跨多台服务器分布的应用提供可扩展性。

特别是对于云解决方案，我们应该使用分布式缓存而不是内存缓存，因为云平台是虚拟化且负载均衡的。

在本节中，我们将使用 Azure Redis 缓存为汽车服务中心应用启用缓存机制。Azure Redis 缓存是 Microsoft Azure 提供的一种缓存服务，它使用了开源的 Redis 缓存框架（一种内存数据结构存储）。

与 Azure 存储模拟器类似，我们可以在本地开发机器上使用 Redis 本地安装来支持开发阶段的缓存实现。在生产阶段，我们可以在 Azure Redis 缓存中创建一个新的 Redis 缓存。在开发缓存和生产缓存之间切换将通过一个简单的 `ConnectionString` 设置更改来完成。

首先，我们需要在本地机器上安装 Redis。为此，我们需要安装 Chocolatey（一个 Windows 包管理器）。以管理员模式打开命令行提示符，并运行以下命令，如图 7-29 所示：

```
@powershell -NoProfile -ExecutionPolicy Bypass -Command “iex ((New-Object System.Net.WebClient).DownloadString(‘ https://chocolatey.org/install.ps1 ’))” && SET “PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin”
```

![A448765_1_En_7_Fig29_HTML.jpg](img/A448765_1_En_7_Fig29_HTML.jpg)

图 7-29. 在本地机器上安装 Chocolatey

使用以下命令安装 Redis 缓存，如图 7-30 所示：

```
choco install redis-64
```

![A448765_1_En_7_Fig30_HTML.jpg](img/A448765_1_En_7_Fig30_HTML.jpg)

图 7-30. 在本地机器上安装 Redis 缓存

通过运行以下命令在本地机器上启动 Redis 服务器，如图 7-31 所示：

```
Redis-server
```

![A448765_1_En_7_Fig31_HTML.jpg](img/A448765_1_En_7_Fig31_HTML.jpg)

图 7-31. 在本地机器上启动 Redis 缓存

Redis 缓存已启动并运行。现在，我们将通过在 `ASC.Web` 项目中安装 `Microsoft.Extensions.Caching.Redis` NuGet 包来启用 Redis 缓存，如图 7-32 所示。

![A448765_1_En_7_Fig32_HTML.jpg](img/A448765_1_En_7_Fig32_HTML.jpg)

图 7-32. 将 `Microsoft.Extensions.Caching.Redis` NuGet 包安装到 `ASC.Web` 项目

将缓存配置添加到 `appsettings.json` 文件中，如清单 7-33 所示。

```
"CacheSettings": {
"CacheConnectionString": "localhost",
"CacheInstance": "ASCInstance"
},
清单 7-33. appsettings.json 文件中的缓存配置
```

我们需要在 `Startup` 类中添加 Redis 缓存服务，如清单 7-34 所示，其配置从 `appsettings.json` 文件中提取。注释掉 `AddDistributedMemoryCache` 并使用 `AddDistributedRedisCache`。

```
//services.AddDistributedMemoryCache();
services.AddDistributedRedisCache(options =>
{
options.Configuration = Configuration.GetSection("CacheSettings:CacheConnectionString").Value;
options.InstanceName = Configuration.GetSection("CacheSettings:CacheInstance").Value;
});
清单 7-34. 在 Startup 类中配置 Redis 缓存
```

现在，我们可以通过在任何类中注入 `IDistributedCache`，并使用 `IDistributedCache` 的 `SetString/Set` 和 `GetString/Get` 扩展方法来分别设置和检索对象，从而在我们的应用中使用 Redis 分布式缓存。

在 `ASC.Web` 项目的 `Data` 文件夹中创建一个名为 `MasterDataCache` 的类文件，如清单 7-35 所示。此类将从 Azure 存储中填充数据并保存到缓存中。

```
public class MasterDataCache
{
public List Keys { get; set; }
public List Values { get; set; }
}
清单 7-35. MasterDataCache 类
```

注意：除了主要用于管理主数据的 `MasterDataController` 之外，我们将在整个应用中，在需要用到主数据的地方，都使用 `MasterDataCache`。

我们将在与 `MasterDataCache` 相同的类文件中创建 `IMasterDataCacheOperations` 接口，如清单 7-36 所示。`IMasterDataCacheOperations` 包含执行以下缓存相关操作的方法：

*   在缓存中创建所有主数据
*   从缓存中检索主数据

```
public interface IMasterDataCacheOperations
{
Task GetMasterDataCache();
Task CreateMasterDataCache();
}
清单 7-36. IMasterDataCacheOperations 接口
```

`IMasterDataCacheOperations` 的实现创建在同一个类文件中，如清单 7-37 所示。`MasterDataCacheOperations` 使用 `IMasterDataOperations` 的方法，创建 `MasterDataCache` 对象并将其保存到缓存中。`GetMasterDataCache` 方法将从缓存中读取 `MasterDataCache` 并将其返回给调用者。检索到的主键和值在缓存之前会根据 `IsActive` 标志进行过滤。

注意：在将 `MasterDataCache` 对象存储到缓存之前，我们使用 JSON 序列化将其序列化为字符串。类似地，在从缓存中读回字符串后，我们将其反序列化回 `MasterDataCache` 对象。

```
public class MasterDataCacheOperations : IMasterDataCacheOperations
{
    private readonly IDistributedCache _cache;
    private readonly IMasterDataOperations _masterData;
    private readonly string MasterDataCacheName = "MasterDataCache";

    public MasterDataCacheOperations(IDistributedCache cache, IMasterDataOperations masterData)
    {
        _cache = cache;
        _masterData = masterData;
    }

    public async Task CreateMasterDataCacheAsync()
    {
        var masterDataCache = new MasterDataCache
        {
            Keys = (await _masterData.GetAllMasterKeysAsync()).Where(p => p.IsActive == true).ToList(),
            Values = (await _masterData.GetAllMasterValuesAsync()).Where(p => p.IsActive == true).ToList()
        };
        await _cache.SetStringAsync(MasterDataCacheName, JsonConvert.SerializeObject(masterDataCache));
    }

    public async Task GetMasterDataCacheAsync()
    {
        return JsonConvert.DeserializeObject(await _cache.GetStringAsync(MasterDataCacheName));
    }
}
```

清单 7-37. `MasterDataCacheOperations` 类

为了使用 `MasterDataCache` API，我们需要在 `Startup` 类的 `ConfigureServices` 方法中解析 `IMasterDataCacheOperations`，如清单 7-38 所示。

```
services.AddSingleton<IMasterDataCacheOperations, MasterDataCacheOperations>();
```

清单 7-38. 解析 `IMasterDataCacheOperations` 的依赖关系

作为应用启动的一部分，我们将在 `Startup` 类的 `Configure` 方法中调用 `CreateMasterDataCache` 方法，如清单 7-39 所示。

```
public async void Configure(IApplicationBuilder app,
    IHostingEnvironment env,
    ILoggerFactory loggerFactory,
    IIdentitySeed storageSeed,
    IMasterDataCacheOperations masterDataCacheOperations,
    IUnitOfWork unitOfWork)
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();

    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseDatabaseErrorPage();
        app.UseBrowserLink();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
    }

    app.UseSession();
    app.UseStaticFiles();
    app.UseIdentity();
    app.UseGoogleAuthentication(new GoogleOptions()
    {
        ClientId = Configuration["Google:Identity:ClientId"],
        ClientSecret = Configuration["Google:Identity:ClientSecret"]
    });

    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });

    await storageSeed.Seed(app.ApplicationServices.GetService<ICarTypeRepository>(),
        app.ApplicationServices.GetService<ICarStatusRepository>(),
        app.ApplicationServices.GetService<ICarRepository>());

    var models = Assembly.Load(new AssemblyName("ASC.Models")).GetTypes().Where(type => type.Namespace == "ASC.Models.Models");
    foreach (var model in models)
    {
        var repositoryInstance = Activator.CreateInstance(typeof(Repository<>).MakeGenericType(model), unitOfWork);
        MethodInfo method = typeof(Repository<>).MakeGenericType(model).GetMethod("CreateTableAsync");
        method.Invoke(repositoryInstance, new object[0]);
    }

    await masterDataCacheOperations.CreateMasterDataCacheAsync();
}
```

清单 7-39. 更新后的 `Startup` 类 `Configure` 方法，包含 `MasterDataCacheOperations`

运行应用程序，并导航到我们目前开发的任意屏幕。要检查缓存是否已正确创建，请打开另一个命令行提示符，并执行以下 `redis-cli` 命令，如图 7-33 所示。您应该会看到已创建的主数据缓存。

```
redis-cli
keys *
hgetall ASCInstanceMasterDataCache
```

![A448765_1_En_7_Fig33_HTML.jpg](img/A448765_1_En_7_Fig33_HTML.jpg)

图 7-33. Redis 缓存控制台中的主数据

我们可以通过将 `IMasterDataCacheOperations` 注入到任何控制器或类中，并调用 `GetMasterDataCacheAsync` 方法，在代码中检索主数据缓存。

> **注意**
> ASP.NET Core 中的 Session 实现需要将 `IDistributedCache` 配置为 Session 保存和检索的存储。由于我们为整个应用程序配置了 Redis 分布式缓存，因此即使是 Session 也会使用 Redis 缓存作为其存储。

登录后导航到主密钥页面。现在，如果我们在 `redis-cli` 中检查密钥，将会有一个为 `MasterKeys` 的 Session 值创建的新密钥，该值存储在 `MasterValues` 操作中，如图 7-34 所示。

![A448765_1_En_7_Fig34_HTML.jpg](img/A448765_1_En_7_Fig34_HTML.jpg)

图 7-34. Redis 缓存控制台中的 Session 数据

我们需要做的最后一项更改是：每当主密钥或值发生更改，或者创建新的主密钥或值时，使缓存失效。要使缓存失效，我们需要从 `MasterKeys`、`MasterValues` 和 `UploadExcel` 的 POST 操作中调用 `CreateMasterDataCacheAsync` 方法，该方法将使用来自 Azure 存储的完整数据重新创建缓存。

> **注意**
> 在 `MasterKeys`、`MasterValues` 和 `UploadExcel` 的 POST 操作中使缓存失效所需的代码更改，可以在本书附带的代码示例中找到。

## 总结

在本章开始时，您了解了应用程序在其整个生命周期中将要处理的数据类型。主数据在维护数据完整性方面起着至关重要的作用，并且它充当系统集成的通用参考点。对于汽车服务中心应用程序，您确定了主密钥（例如，车辆类型和状态）及其对应的值。

您创建了用于将主密钥和值持久化到 Azure 存储的主数据实体。随后，您创建了一个类库来保存管理主数据操作的业务逻辑。您为业务项目在 Web 项目中配置了依赖注入，并将工作单元注入到主数据操作层，从而实现了层与层之间的解耦。然后，您开发了用于管理主密钥和主值的屏幕，在此过程中，您使用了 `AutoMapper` 将数据模型映射到视图模型。

在本章后面部分，您使用`EPPlus.Core` NuGet 包构建了一个简单的 Excel 解析器，以便管理员可以通过 Excel 文件将主数据上传到 Azure 存储。您还使用 Materialize 开发了一个模态弹出窗口，以便管理员可以将主数据的 Excel 文件上传到服务器。

最后，为了提高应用程序性能并消除对主数据的冗余存储调用，您为汽车服务中心启用了 Redis 缓存。Redis 缓存的配置存储在`appsettings.json`文件中，该文件将被 Azure Redis 缓存`ConnectionString`替换。汽车服务中心应用程序不仅会使用 Redis 缓存来保存主数据，还会使用它来保存 Session 值，因为 ASP.NET Core 的 Session 实现依赖于分布式缓存进行存储。