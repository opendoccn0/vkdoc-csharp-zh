# 13. 异步数据操作与多数据库上下文

在本章中，你将学习两个最终的关键概念——异步操作以及在解决方案中使用多个数据库上下文。

在本章结束时，你将学会如何处理异步操作，这有助于充分利用当今多核计算机系统的全部性能。

此外，你还将了解如何在解决方案中使用多个数据库上下文。使用多个上下文可以成为一个强大的工具，例如为一套应用程序构建你自己的单点登录解决方案，或者为你的解决方案提供对多个数据系统的连接。

## 异步操作

你需要学习的第一个概念是处理异步操作。到目前为止，学习活动中的所有代码都是通过所有方法同步执行的。然而，在大多数实际应用中，你将利用异步编程的强大功能，包括通过 EF 使用异步数据库操作。

### 多线程编程

随着计算机架构从以处理器速度为主要衡量标准转变为以处理器速度加核心数为主要衡量标准，多线程编程在构建实用且高性能的解决方案方面变得更加流行和重要。

多线程编程的主要问题在于其难度。在深入多线程编程之前，需要考虑许多问题。竞态条件会导致你的异步代码无序执行进程或方法。线程池耗尽可用线程，仍可能导致程序的部分组件无响应。在最坏的情况下，线程陷入无限循环，整个应用程序变得无响应。

由于异步编程的整体难度，其最初的采用率并不高。事实上，在 `TaskParallelLibrary` 引入之前，对于大多数开发者来说，其主要用途可能只是防止桌面窗体在按下按钮后后台运行进程时看起来被锁定。我甚至在 2009 年写过一篇博客文章，介绍如何使用事件、委托和线程来避免桌面应用程序中出现这个特定问题。

由于多线程编程的难度以及与之相关的各种技术问题，.Net Framework 进行了扩展，使得多线程编程更容易正确实现。

### Async、await 和 TaskParallelLibrary

在 .Net 世界中，`async` 和 `await` 关键字首次出现在 .Net 3.0 Framework 中，但直到 .Net 4 中引入 `TaskParallelLibrary`（TPL）后才被广泛采用和使用。

TPL 使所有开发者都能够指定带有返回类型的 `Task` 操作，这些返回类型已成为我们在异步代码中所依赖的。借助 TPL，我们还可以依赖并发问题得到正确处理这一事实。例如，使用 `await` 运算符或请求获取并行操作的结果，可以确保你的代码在线程操作完成之前不会继续执行。

### 为最终用户提供响应式解决方案

为了更深入地理解这一点，可以想想 2000 年代初到 2010 年左右的网站。也许你甚至听说过 *web 2.0* 这个术语。在 *web 2.0* 以及 2000 年代末到 2010 年代发生的其他举措之前，网站大多是一个用户为自己做一件事，或者执行一些基本职责，或者只是简单的静态文件。*Web 2.0* 真正抓住了这样一个理念：应该有多个用户在同一个系统中交互，并且每个用户都应该实时看到信息。

随着 *web 2.0* 的出现，期望你的更改能立即反映给同一系统的其他用户变得更加普遍。这导致了 Web 服务的新方法，并转向了 `REST API`，以及像 `AjaxControlToolkit` 和 `SignalR` 这样的技术，以提供一种能力，使程序员不必直接处理 `websockets`。最终，作为部分页面一部分的实时仪表板能够立即向最终用户显示结果。单线程方法需要加载所有页面数据然后渲染，并且还需要从服务器获取所有页面数据以重新渲染哪怕是最小的更改，而 *web 2.0* 本质上将我们带到了多线程网页的时代，页面的不同部分响应不同的线程，不再需要重新加载整个页面就能看到某个指标上的简单变化。

所有这些都将你带到了你希望数据库也能达到的状态。如果你创建了一个需要从数据库获取十条不同信息的仪表板，你不希望数据库调用阻止页面工作，也不希望页面等待所有十个调用完成才响应。

通过将数据库调用放入异步操作中，你的 Web 解决方案也可以保持异步，并且网站的整体响应性会显得更好，即使仍然存在导致流程瓶颈的调用。

### 异步数据库操作

借助 TPL 以及定义基于线程操作的返回类型的能力，你可以充分利用处理器架构的全部性能。在你的操作中使用 `async` 和 `await` 可以掩盖你自己进行多线程繁重工作的需要，并且你可以获得一个响应性更好的解决方案，同时减少对多线程相关底层问题的担忧。

将数据库操作也编程为异步方式，从而让你能够充分利用 TPL 以及 `async` 和 `await` 关键字的全部能力。

换句话说，通过使用异步数据库操作，你可以像以同步方式处理命令一样进行编程，同时利用多核处理器和底层可用的多线程能力。利用异步数据库操作最终有助于你在以最高效的方式查询数据库的同时，保持应用程序的响应性。

### 基本异步语法

这里无需赘述过多细节，将方法设置为使用异步操作非常直接。本章后续的第一个活动中将详细涵盖所有内容。

总结实现异步操作所需的内容，主要变更要求你：

- 将所有方法重构为 `async Task` 操作

- 将所有数据库调用改为使用 EF 内置的异步功能

- 重构所有无法按异步模式编写的查询

- 在整个应用程序中使用 `async/await` 模式

- 展示如何从同步上下文中执行异步操作

## 多数据库上下文

在大多数应用程序中，单个数据库上下文即可满足需求。然而，虽然并非必需且最终应谨慎使用，但有时使用多个上下文会带来好处。

### 单点登录（SSO）

我能想到的需要使用多个数据库上下文的最常见原因是：在公司拥有一套应用程序套件，并且希望为用户提供自定义登录功能（在 Azure AD 或本地 Active Directory 之外）的场景。另一个类似场景涉及用户希望通过第三方提供商登录，例如你的解决方案开放使用 Azure AD、本地 Active Directory 以及 Facebook 或 Google 等其他社交登录。无论登录方式如何，当你想跨多个应用程序跟踪同一用户时，创建 SSO 解决方案仍然是最佳选择。

在 SSO 解决方案中，无需要求用户为所有应用程序注册，你可以使用单个数据库来跟踪用户。一旦用户在你的某个应用程序中注册，同一用户名和密码组合即可用于所有应用程序。

诚然，你可以通过后台进程在所有应用程序的用户管理表中复制数据。但是，如果所有应用程序都连接并使用同一个身份数据库，那么你可以减少大量工作，并降低在过程中引入错误的机会。

### 业务单元

另一种可能适合使用多个上下文的解决方案是：你希望将公司内的不同单元分离到各自的数据库解决方案中，同时提供一个单一的应用程序来与数据交互。

例如，考虑一家大型银行公司，其工作单元涉及会计实务、客户管理、金融投资运营、市场营销、保险、贷款和催收。

在这家公司中，某些员工可能需要访问所有单元中的部分信息，例如包含余额以及可能包含付款和余额历史记录的客户账户，同时结合抵押贷款和/或信用卡信息。其他业务单元可能只需要访问其中一两条信息。例如，市场营销员工可能只需要访问客户姓名和地址信息。此外，某些信息可能完全保密，并且由于法规要求，了解这些信息的细节可能导致违反联邦法律（例如《贷款公平法》）。在这种情况下，保持清晰的关注点分离至关重要，这能提供用户无论有意还是无意都无法绕过的边界。

当存在此类情况时，你可能需要跨业务线应用程序公开某些共享数据，或者可能需要直接创建上下文，仅利用每个系统中应可访问的部分。同样，这里的选择取决于哪种方式对你的公司更有利——从通过后台作业按时间间隔同步数据，到直接即时访问你能提供的最有效数据集，作为开发人员，选择权和实现方式将由你负责。

### 多上下文需要更多工作

如果你的解决方案将使用多个上下文，有几件事需要注意。

首先要确保处理的是上下文的注入以及在启动时创建上下文。大多数应用程序会在启动时注入其上下文，但在多上下文解决方案中，你还需要包含任何额外的上下文。使用额外的上下文通常还需要一个能够利用共享上下文的共享库。

使用多个上下文时第二个关键信息是了解要在包管理器控制台中运行的命令。对于单个上下文，可以随意运行简单的 `add-migration` 或 `update-database` 命令。一旦在解决方案中引入了第二个上下文，PMC 将需要你在运行这些命令时明确指定要使用哪个上下文。

第三件需要注意的事情是，使用多个上下文通常要求整个团队在单元测试和接口隔离方面采用的标准和方法保持一致。虽然你在这些领域没有某些标准也能勉强应付，但围绕流程制定标准意味着任何围绕上下文开发的库都是基于共同的框架和思维方式开发的，并且预期会经过完整的单元测试和集成测试。

最后，如果使用多个上下文时存在安全问题，应该能够轻松获得上下文的只读版本。这在任何场景中可能都很重要，但在跨多个数据库工作时变得更加关键。

### 付诸实践

你现在已经了解了异步操作和数据库，以及使用多个上下文的知识，是时候实现几个示例，看看在实际例子中是如何运作的了。

本章的第一个活动将让你有机会将库存数据库解决方案重构为使用异步操作。在第二个活动中，你将获取最新版本的 `InventoryManager` 数据库，并将其与一个在第二个上下文中具有用户管理的 Web 解决方案相结合，以模拟 SSO 解决方案。

## 活动 13-1：异步数据库操作

在本章的第一个活动中，你将把现有的数据库解决方案重构为使用异步操作。

此活动的主要目的是让你能够实现依赖于 `async/await` 模式的调用。通过这样做，你应该能够释放应用程序以继续处理，并优化数据库操作的性能，从而让你无需繁重工作即可利用多线程的强大功能。

如前所述，有几件事需要重构，这些变更将从数据库层一直向上传递到主程序。这也意味着你必须重构你的测试。最终，这个解决方案将更接近于你在未来任何实际应用程序中会遇到的情况。

### 任务 0：开始

此活动将从活动 12-2 结束时的文件状态继续，当时单元测试和集成测试都已实现。如果你一直按顺序操作，请随意继续使用你的文件。如果你未按顺序加入或需要一套新文件，请获取 `EFCore_Activity13-1_StarterFiles` 并用于此活动。无论哪种方式，一如既往，请参考附录 A 以获取有关使用入门文件的更多信息。

### 任务 1：重构数据库层

在第一个任务中，你将从基础数据库层开始，逐层向上工作。到活动结束时，你将重构所有调用和方法，使其作为对数据库的异步调用运行。

#### 步骤 1：修改接口

首先修改接口，使每个操作都作为 `Task` 运行，要么是 void 类型，要么返回一个值（`Task` 或 `Task<T>`）。具体做法是将所有 `void` 关键字改为 `Task`，并将每个返回类型设置为 `Task` 内部的返回类型。对于接口而言，这意味着需要按照以下说明修改 `InventoryDatabaseLayer` 项目中的文件。请注意，将方法签名改为异步并在代码中使用 `Task` 时，还需要添加 using 语句 `using System.Threading.Tasks;`。

对于 `IItemsRepo.cs` 文件，将代码修改为：

```csharp
public interface IItemsRepo
{
    Task<List<ItemDto>> GetItems();
    Task<List<ItemDto>> GetItemsByDateRange(DateTime minDateValue, DateTime maxDateValue);
    Task<List<GetItemsForListingDto>> GetItemsForListingFromProcedure();
    Task<List<GetItemsTotalValueDto>> GetItemsTotalValues(bool isActive);
    Task<List<ItemsWithGenresAndCategoriesDto>> GetItemsWithGenresAndCategories();
    Task UpsertItem(Item item);
    Task UpsertItems(List<Item> items);
    Task DeleteItem(int id);
    Task DeleteItems(List<int> itemIds);
}
```

对于 `ICategoriesRepo.cs`，将代码修改为：

```csharp
public interface ICategoriesRepo
{
    Task<List<CategoryDto>> ListCategoriesAndDetails();
}
```

修改完这两个文件后，构建项目。当然会出现大量错误，你可以参考错误列表，确保在修改过程中所有代码都已更新（见图 13-1）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig1_HTML.jpg](img/491632_2_En_13_Fig1_HTML.jpg)

图 13-1

重构接口后的首次构建会出现大量预期中的错误，每个错误都需要修正。

你可以将这些错误作为后续解决问题的路线图。你已经知道，刚才修改的接口由两个实现类来实现。下一步是重新处理这两个实现类。

#### 步骤 2：重新处理实现类

在这一步中，你将重构 `ItemsRepo` 类。首先打开 `ItemsRepo.cs` 文件。

虽然你会看到 `IItemsRepo` 接口声明下方出现红色波浪线，但**不要**选择“*实现接口*”，否则会生成大量重复方法。相反，你需要逐个修复现有方法及其内部执行的代码。你不需要添加任何变量，也无需修改实现类中的构造函数。

对于每个方法，就像在接口中做的那样，将非 void 的返回类型包装为 `Task<T>`（其中 `T` 是原有的返回类型），或者将任何 `void` 方法替换为 `Task` 声明。此外，你还需要在每个方法声明中添加 `async` 关键字。当以异步方式调用方法时，还需要在调用前加上 `await` 关键字。稍后你将获得重构每个方法的具体代码。

另外，与接口类似，如果尚未添加 `System.Threading.Tasks` 的 using 语句，也需要添加。

首先，按如下方式重构 `GetItems` 方法：

```csharp
public async Task<List<ItemDto>> GetItems()
{
    return await _context.Items.Include(x => x.Category)
        .Where(x => !x.IsDeleted)
        .OrderBy(x => x.Name).ToListAsync();
}
```

请注意，这里使用了 `await` 关键字，并通过 `ToListAsync` 而非 `ToList` 来返回结果。同时注意，一旦该语句变为异步，就不能再像之前那样在调用中使用 `.AsEnumerable()`。

接下来，将 `GetItemsByDateRange` 重构为：

```csharp
public async Task<List<ItemDto>> GetItemsByDateRange(DateTime minDateValue, DateTime maxDateValue)
{
    return await _context.Items.Include(x => x.Category)
        .Where(x => x.CreatedDate >= minDateValue && x.CreatedDate <= maxDateValue)
        .ProjectTo<ItemDto>(_mapper.ConfigurationProvider)
        .ToListAsync();
}
```

注意，你在重构过程中顺便清理了一些细节。这里直接返回了结果，因为不需要使用变量。

按如下方式重构 `GetItemsForListingFromProcedure` 方法：

```csharp
public async Task<List<GetItemsForListingDto>> GetItemsForListingFromProcedure()
{
    return await _context.ItemsForListing.FromSqlRaw("EXECUTE dbo.GetItemsForListing").ToListAsync();
}
```

与之前的方法类似，通常只需添加 `async` 关键字，然后将调用改为使用 `await` 并返回 `ToListAsync`。

使用相同技术，将 `GetItemsTotalValues` 修改为：

```csharp
public async Task<List<GetItemsTotalValueDto>> GetItemsTotalValues(bool isActive)
{
    var isActiveParm = new SqlParameter("IsActive", 1);
    return await _context.GetItemsTotalValues
        .FromSqlRaw("SELECT * from [dbo].[GetItemsTotalValue] (@IsActive)", isActiveParm)
        .ToListAsync();
}
```

`GetItemsWithGenresAndCategories` 重构为：

```csharp
public async Task<List<ItemsWithGenresAndCategoriesDto>> GetItemsWithGenresAndCategories()
{
    return await _context.FullItemDetailDtos.ToListAsync();
}
```

通过更新 `GetItemsWithGenresAndCategories` 来完成 Get/List 操作，如下所示：

```csharp
public async Task<List<ItemsWithGenresAndCategoriesDto>> GetItemsWithGenresAndCategories()
{
    return await _context.FullItemDetailDtos
        .FromSqlRaw("SELECT * FROM [dbo].[vwFullItemDetails]")
        .OrderBy(x => x.ItemName).ThenBy(x => x.GenreName)
        .ThenBy(x => x.Category).ThenBy(x => x.PlayerName)
        .ToListAsync();
}
```

对于 `UpsertItem` 方法，你需要重构该方法以及 `UpsertItem` 方法内部调用的两个私有方法。将 `UpsertItem` 修改为：

```
public async Task UpsertItem(Item item)
{
if (item.Id > 0)
{
return await UpdateItem(item);
}
return await CreateItem(item);
}
```

然后按如下方式更新私有方法 `UpdateItem` 和 `CreateItem`：

```csharp
private async Task CreateItem(Item item)
{
    await _context.Items.AddAsync(item);
    await _context.SaveChangesAsync();
    var newItem = await _context.Items
        .FirstOrDefaultAsync(x => x.Name.ToLower().Equals(item.Name.ToLower()));
    if (newItem == null) throw new Exception("无法按预期创建项目");
    return newItem.Id;
}

private async Task UpdateItem(Item item)
{
    var dbItem = await _context.Items
        .Include(x => x.Category)
        .Include(x => x.ItemGenres)
        .Include(x => x.Players)
        .FirstOrDefaultAsync(x => x.Id == item.Id);
    if (dbItem == null) throw new Exception("未找到项目");
    dbItem.CategoryId = item.CategoryId;
    dbItem.CurrentOrFinalPrice = item.CurrentOrFinalPrice;
    dbItem.Description = item.Description;
    dbItem.IsActive = item.IsActive;
    dbItem.IsDeleted = item.IsDeleted;
    dbItem.IsOnSale = item.IsOnSale;
    if (item.ItemGenres != null)
    {
        dbItem.ItemGenres = item.ItemGenres;
    }
    dbItem.Name = item.Name;
    dbItem.Notes = item.Notes;
    if (item.Players != null)
    {
        dbItem.Players = item.Players;
    }
    dbItem.PurchasedDate = item.PurchasedDate;
    dbItem.PurchasePrice = item.PurchasePrice;
    dbItem.Quantity = item.Quantity;
    dbItem.SoldDate = item.SoldDate;
    await _context.SaveChangesAsync();
    return item.Id;
}
```

要修改 `UpsertItems`，只需在方法签名中添加 `async` 关键字和返回类型 `Task`，然后在调用 `UpsertItem` 时使用 `await` 关键字：

```csharp
public async Task UpsertItems(List items)
{
    using (var scope = new TransactionScope(TransactionScopeOption.Required
        , new TransactionOptions
        { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        try
        {
            foreach (var item in items)
            {
                var success = await UpsertItem(item) > 0;
                if (!success) throw new Exception($"保存项目 {item.Name} 时出错");
            }
            scope.Complete();
        }
        catch (Exception ex)
        {
            //记录日志：
            Debug.WriteLine(ex.ToString());
            //transaction.Rollback();
            throw;
        }
    }
}
```

最后，将 `DeleteItem` 和 `DeleteItems` 修改为以下代码：

```csharp
public async Task DeleteItem(int id)
{
    var item = await _context.Items.FirstOrDefaultAsync(x => x.Id == id);
    if (item == null) throw new Exception("未找到项目");
    item.IsDeleted = true;
    await _context.SaveChangesAsync();
}

public async Task DeleteItems(List itemIds)
{
    using (var scope = new TransactionScope(TransactionScopeOption.Required
        , new TransactionOptions
        { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        try
        {
            foreach (var itemId in itemIds)
            {
                await DeleteItem(itemId);
            }
            scope.Complete();
        }
        catch (Exception ex)
        {
            Debug.WriteLine(ex.ToString());
            throw;  //确保事务失败这一情况被知晓
        }
    }
}
```

为了在数据库层完成异步操作，将 `CategoriesRepo` 方法 `ListCategoriesAndDetails` 重构为以下形式（不要忘记添加 `System.Threading.Tasks` 的 using 语句）：

```csharp
public async Task> ListCategoriesAndDetails()
{
    return await _context.Categories
        .Include(x => x.CategoryDetail)
        .ProjectTo(_mapper.ConfigurationProvider).ToListAsync();
}
```

### 任务 2：重构集成测试

既然基础数据库层已为异步操作重构完毕，你需要重构单元测试以正确调用这些方法。此外，重构测试将允许你测试代码，并确保在此过程中没有破坏任何东西，即使系统的其余部分尚未完全重构。

#### 步骤 1：重构集成测试

遗憾的是，该系统并未经过全面测试，只有少数几个测试需要重构。当然，在现实世界中，你需要测试每个方法以及每个方法中的每条路径。

对于此任务，首先修改 `InventoryManagerIntegrationTests` 项目中的 `TestGetItems`，使其成为一个异步测试方法，然后以异步方式利用数据库，按如下方式重构测试：

```markdown
```csharp
[Fact]
public async Task TestGetItems()
{
    using (var context = new InventoryDbContext(_options))
    {
        //执行
        _dbRepo = new ItemsRepo(context, _mapper);
        var items = await _dbRepo.GetItems();
        //...其余代码保持不变。
    }
}
```

接下来，按如下方式更新 `TestCategoryColors` 方法：

```csharp
[Theory]
[InlineData(CAT1_NAME, COLOR_BLUE, COLOR_BLUE_VALUE)]
[InlineData(CAT2_NAME, COLOR_RED, COLOR_RED_VALUE)]
[InlineData(CAT3_NAME, COLOR_GREEN, COLOR_GREEN_VALUE)]
public async Task TestCategoryColors(string name, string color, string colorValue)
{
    //准备
    using (var context = new InventoryDbContext(_options))
    {
        //执行
        var categoriesRepo = new CategoriesRepo(context, _mapper);
        var categories = await categoriesRepo.ListCategoriesAndDetails();
        //其余代码保持不变
    }
}
```

如你所见，大部分工作都在数据库层本身完成，而以异步方式利用结果并不需要大量的返工。

#### 步骤 2：运行集成测试

目前，解决方案仍然无法生成。但是，如果你生成解决方案，你会发现错误现在被推到了更高级别，即单元测试和业务层项目中（参见图 13-2）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig2_HTML.jpg](img/491632_2_En_13_Fig2_HTML.jpg)

**图 13-2**

随着数据库层和集成测试的重构完成，错误现在被推到了调用堆栈中更高的业务层和单元测试中。重构后，集成测试按预期通过。

由于基础数据库层和集成测试中不存在错误，即使解决方案无法生成，你也可以运行集成测试。现在就这样做，以确保编写的测试仍然按预期通过（如图 13-2 所示）。

### 任务 3：重构业务层

在确认基础数据库层和集成测试按预期工作后，是时候开始重构业务层，使其也变为异步。在此过程中，你还需要以异步方式利用数据库层调用。一旦所有这些都就位，你就可以重构单元测试，使其也以异步方式运行。

#### 步骤 1：修改接口

重构业务层的第一步是重构接口。这与重构数据库层接口所做的工作极为相似。

要完成此步骤，请修改接口，使其在返回类型 `T` 时返回 `Task<T>` 而不是 `T`。进一步将任何 `void` 方法修改为仅返回类型 `Task`。添加 `using` 语句 `using System.Threading.Tasks`。

```csharp
public interface IItemsService
{
    Task> GetItems();
    Task> GetItemsByDateRange(DateTime minDateValue, DateTime maxDateValue);
    Task> GetItemsForListingFromProcedure();
    Task> GetItemsTotalValues(bool isActive);
    Task GetAllItemsPipeDelimitedString();
    Task GetAllItemsPipeDelimitedString();
    Task> GetItemsWithGenresAndCategories();
    Task UpsertItem(CreateOrUpdateItemDto item);
    Task UpsertItems(List item);
    Task DeleteItem(int id);
    Task DeleteItems(List itemIds);
}
```

接下来，以相同方式修改 `ICategoriesService` 接口：

```csharp
public interface ICategoriesService
{
    Task> ListCategoriesAndDetails();
}
```

#### 步骤 2：重构实现

与数据库层的重构类似，要使两个业务层服务按预期工作，只需将每个方法修改为异步，添加 `using` 语句，将返回类型改为 `Task<T>` 而非 `T`，以及 `Task` 而非 `void`，然后使用 `await` 关键字对相应的数据库层调用进行异步处理。

`ItemsService` 的最终代码如下所示：
```

```markdown
`ItemsService` 类的最终代码如下：

```csharp
public class ItemsService : IItemsService
{
    private readonly IItemsRepo _dbRepo;
    private readonly IMapper _mapper;
    public ItemsService(InventoryDbContext dbContext, IMapper mapper)
    {
        _dbRepo = new ItemsRepo(dbContext, mapper);
        _mapper = mapper;
    }
    public ItemsService(IItemsRepo dbRepo, IMapper mapper)
    {
        _dbRepo = dbRepo;
        _mapper = mapper;
    }
    public async Task<List<ItemDto>> GetItems()
    {
        return _mapper.Map<List<ItemDto>>(await _dbRepo.GetItems());
    }
    public async Task<List<ItemDto>> GetItemsByDateRange(DateTime minDateValue, DateTime maxDateValue)
    {
        return await _dbRepo.GetItemsByDateRange(minDateValue, maxDateValue);
    }
    public async Task<List<ItemDto>> GetItemsForListingFromProcedure()
    {
        return await _dbRepo.GetItemsForListingFromProcedure();
    }
    public async Task<List<ItemDto>> GetItemsTotalValues(bool isActive)
    {
        return await _dbRepo.GetItemsTotalValues(isActive);
    }
    public async Task<string> GetAllItemsPipeDelimitedString()
    {
        var items = await GetItems();
        return string.Join('|', items);
    }
    public async Task<List<ItemDto>> GetItemsWithGenresAndCategories()
    {
        return await _dbRepo.GetItemsWithGenresAndCategories();
    }
    public async Task UpsertItem(CreateOrUpdateItemDto item)
    {
        if (item.CategoryId <= 0)
        {
            throw new ArgumentException("CategoryId must be greater than 0");
        }
        await _dbRepo.UpsertItem(_mapper.Map<Item>(item));
    }
    public async Task UpsertItems(List<CreateOrUpdateItemDto> items)
    {
        try
        {
            await _dbRepo.UpsertItems(_mapper.Map<List<Item>>(items));
        }
        catch (Exception ex)
        {
            //TODO: better logging/not squelching
            Console.WriteLine($"The transaction has failed: {ex.Message}");
        }
    }
    public async Task DeleteItem(int id)
    {
        if (id <= 0)
        {
            throw new ArgumentException("Id must be greater than 0");
        }
        await _dbRepo.DeleteItem(id);
    }
    public async Task DeleteItems(List<int> itemIds)
    {
        try
        {
            await _dbRepo.DeleteItems(itemIds);
        }
        catch (Exception ex)
        {
            //TODO: better logging/not squelching
            Console.WriteLine($"The transaction has failed: {ex.Message}");
        }
    }
}
```

`CategoriesService.ListCategoriesAndDetails` 方法的最终代码如下：

```csharp
public async Task<List<CategoryDto>> ListCategoriesAndDetails()
{
    return await _dbRepo.ListCategoriesAndDetails();
}
```

### 任务 4：重构单元测试

现在业务层项目已设置为异步运行，接下来需要重构单元测试，以异步方式使用服务。

#### 步骤 1：重构单元测试

重构单元测试只需修改几行代码。同样，所有测试都需要设置为异步，并且需要使用 `await` 关键字调用业务层。由于只有一个测试，只需修改签名以及对业务层 `GetItems` 的调用。

```csharp
[TestMethod]
public async Task TestGetItems()
{
    var result = await _itemsService.GetItems();
    //其余代码保持不变
}
```

当然，在实际项目中，你需要重构的测试会更多，但你会发现大部分操作同样简单，只有少数复杂方法可能涉及更多改动。

唯一需要修改的是模拟数据。由于项目列表现在以异步方式返回，你需要在同步项目上使用 `Task.FromResult` 调用。修改 `InstantiateItemsRepoMock` 中的代码，将数据设置改为以下这行代码（方法的其余部分保持不变，无需设置为异步方法）：

```csharp
_itemsRepo.Setup(m => m.GetItems()).Returns(Task.FromResult(items));
```

根据当前测试的编写方式，重构单元测试只需这些改动。

#### 步骤 2：运行单元测试

现在单元测试已就绪，重新生成项目，可以看到错误再次被推送到更上层的堆栈中，这次是 `Program` 层（见图 13-3）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig3_HTML.jpg](img/491632_2_En_13_Fig3_HTML.jpg)

**图 13-3**

错误现在全部位于最顶层的 `Program` 类中，而服务层、数据层项目及其测试均无错误。

运行单元测试，确保你编写的所有测试仍然按预期通过（参见图 13-4）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig4_HTML.jpg](img/491632_2_En_13_Fig4_HTML.jpg)

**图 13-4**

重构后单元测试按预期通过。

### 任务 5：重构主程序

本活动的最后一项任务是重构主程序，使其在异步上下文中运行。完成后，你将能够以异步方式调用服务层。

#### 步骤 1：将 `Main` 方法修改为异步

第一个任务相当简单。将 `Main` 方法的签名修改为异步，如下所示：

```csharp
public static async Task Main(string[] args)
```

不要忘记添加 `System.Threading.Tasks` 的 `using` 语句。

#### 步骤 2：将辅助方法修改为异步方法
```

在程序设置为在异步上下文中运行后，现在修改所有包含对服务层调用的方法，根据它们当前返回的是类型 `T` 还是 `void`，分别返回 `Task<T>` 或 `Task`。其中几个方法需要额外调整一两次。

从 `ListInventory` 开始。对于此方法，你只需将 `void` 改为 `async Task`，并在调用 `GetItems` 方法前添加 `await` 关键字：

```csharp
private static async Task ListInventory()
{
    var result = await _itemsService.GetItems();
    result.ForEach(x => Console.WriteLine($"新项目: {x}"));
}
```

对 `GetItemsForListing`、`GetAllActiveItemsAsPipeDelimitedString` 和 `GetItemsTotalValues` 采用类似的模式。请注意，这些方法在你的代码中可能并不相邻，因此要小心地找到正确的方法，并用以下每个方法块进行替换：

**`GetItemsForListing`**：

```csharp
private static async Task GetItemsForListing()
{
    var results = await _itemsService.GetItemsForListingFromProcedure();
    foreach (var item in results)
    {
        var output = $"项目 {item.Name}] {item.Description}";
        if (!string.IsNullOrWhiteSpace(item.CategoryName))
        {
            output = $"{output} 具有类别: {item.CategoryName}";
        }
        Console.WriteLine(output);
    }
}
```

**`GetAllActiveItemsAsPipeDelimitedString`**：

```csharp
private static async Task GetAllActiveItemsAsPipeDelimitedString()
{
    Console.WriteLine($"所有活动项目: {await _itemsService.GetAllItemsPipeDelimitedString()}");
}
```

**`GetItemsTotalValues`**：

```csharp
private static async Task GetItemsTotalValues()
{
    var results = await _itemsService.GetItemsTotalValues(true);
    foreach (var item in results)
    {
        Console.WriteLine($"新项目] {item.Id,-10}" +
                          $"|{item.Name,-50}" +
                          $"|{item.Quantity,-4}" +
                          $"|{item.TotalValue,-5}");
    }
}
```

对于 `GetItemsForListingLinq` 方法，你需要将 `OrderBy` 语句移到 `ForEach` 循环中。异步调用将用于获取数据，然后在此情况下在客户端进行排序。

```csharp
private static async Task GetItemsForListingLinq()
{
    var minDateValue = new DateTime(2021, 1, 1);
    var maxDateValue = new DateTime(2024, 1, 1);
    var results = await _itemsService.GetItemsByDateRange(minDateValue, maxDateValue);
    foreach (var itemDto in results.OrderBy(y => y.CategoryName).ThenBy(z => z.Name))
    {
        Console.WriteLine(itemDto);
    }
}
```

对于其余方法，你只需遵循相同的模式：在方法签名中使用 `async Task` 代替 `void`，然后添加 `await` 关键字。对于 `Create`、`Update` 和 `Delete` 方法，有几个地方需要输入 `await` 关键字，因为对于是否批处理请求，有几种路径可供遵循。确保保持 `GetCategoryId` 方法不变（并且不要删除它）。

由于代码量很大，此处已省略。请注意，你始终可以在最终版本的文件中找到解决方案，但此时你应该能够无需帮助地执行此操作。

### 步骤 3：使 Main 方法中的调用变为异步

当你完成方法的重构后，剩下的唯一事情就是修复 `Main` 方法。

要完成此活动，请在看到绿色波浪线的任何地方使用 `await` 关键字。例如，在调用 `ListInventory`、`GetItemsForListing` 以及其他所有未使用 `await` 关键字调用异步方法的地方添加 `await` 关键字，以便所有这些调用都能按预期使用 `await` 关键字，包括 `if` 语句中对 `CreateMultipleItems`、`UpdateMultipleItems` 和 `DeleteMultipleItems` 的调用。部分更改应如下所示：

```csharp
await ListInventory();
await GetItemsForListing();
await GetAllActiveItemsAsPipeDelimitedString();
await GetItemsTotalValues();
await GetFullItemDetails();
await GetItemsForListingLinq();
await ListCategoriesAndColors();
```

最后，请注意还有三个对 `_itemsService.GetItems` 方法的调用。在每个调用前添加 `await` 关键字，以修复 `ForEach` 语句上的错误。例如，

```csharp
var inventory = _itemsService.GetItems();
```

变为

```csharp
var inventory = await _itemsService.GetItems();
```

此时，你应该能够构建代码且无错误。如果仍有错误，请检查并修复它们。如果你需要任何代码方面的帮助，别忘了查看包含完整解决方案的最终文件。

### 步骤 4：运行程序

一切就绪后，运行程序以查看其实际运行情况。如果你没有使用加密数据库，那么你的解决方案很可能现在就能直接运行。

但是，如果你按照本书的步骤操作，解决方案很可能会遇到运行时错误（参见图 13-5）。是什么导致了这个问题？

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig5_HTML.jpg](img/491632_2_En_13_Fig5_HTML.jpg)

图 13-5

数据库深处存在一个加密问题导致的错误

如果你追踪这个问题，错误一直发生在数据库层，即调用 `GetItems` 的地方。然而，你可能会想为什么会发生这种情况，因为测试清楚地表明它按预期工作。如果你还没猜到，问题在于真实数据库是加密的（如果你的数据库没有加密，你就不会看到这个错误）。然而，单元测试使用的是未加密的内存数据库版本。

那么，你现在该怎么办？这是否意味着测试毫无意义？

虽然有可能让内存数据库使用始终加密的架构，但重构的工作量可能很大，因为你可能需要在测试实例化期间，使用 T-SQL 查询显式创建每个表，或者使用 T-SQL 命令修改内存数据库。

尽管测试没有暴露这个错误，但这仍然不是徒劳的努力，但极其重要的是要注意，即使进行了测试，使用与你部署的数据库不同的数据库也可能会产生一些脱节。作为开发人员，你的职责之一就是确保你已经考虑到了所有这些可能的问题。最后，永远记住，仅仅因为你运行了测试套件，并不总是意味着你已经安全地测试了解决方案。你还应该始终以用户的身份进行测试，以确保没有功能未被你的测试正确测试或覆盖，或者在这种情况下，需要付出过多的额外努力才能有效测试。

### 第 5 步：修复加密与异步操作引发的问题

最后，你需要修复程序中因使用异步代码以及底层数据库采用始终加密列而出现的几个问题。

一路返回到数据库层，将 `GetItems` 方法修改如下：

```csharp
public async Task<List<Item>> GetItems()
{
    var items = await _context.Items.Include(x => x.Category)
                                    .Where(x => !x.IsDeleted).ToListAsync();
    return items;
}
```

在 `GetItemsWithGenresAndCategories` 方法中，还需要对类似问题进行额外修复。这里，不要直接返回未排序的结果，而是重构该方法，先获取结果，再按照原始编码的顺序返回结果：

```
public async Task<List<FullItemDetailDto>> GetItemsWithGenresAndCategories()
{
    var result = await _context.FullItemDetailDtos
        .FromSqlRaw("SELECT * FROM [dbo].[vwFullItemDetails]")
        .ToListAsync();
    return result.OrderBy(x => x.ItemName).ThenBy(x => x.GenreName)
        .ThenBy(x => x.Category).ThenBy(x => x.PlayerName).ToList();
}
```

现在运行程序，在尝试创建条目之前一切正常。

`CreateItem` 方法中的代码同样会因异步调用与底层加密的组合而出现问题。按当前代码，如果你运行程序并尝试创建一个新条目（暂不使用批处理，仅创建单个条目），将会再次遇到加密错误（见图 13-6）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig6_HTML.jpg](img/491632_2_En_13_Fig6_HTML.jpg)

图 13-6

加密与异步调用导致 `CreateItem` 方法出现更多错误

要解决此问题，关键在于先获取结果，再进行排序和过滤等操作。在这种情况下，需要先获取结果，然后匹配数据。这与之前遇到的问题相同——在客户端解密结果之前，无法对加密列进行过滤和排序。

在 `InventoryDatabaseLayer` 项目的 `ItemsRepo` 类中，将 `CreateItem` 方法中的代码：

```csharp
var newItem = await _context.Items
    .FirstOrDefaultAsync(x => x.Name.ToLower().Equals(item.Name.ToLower()));
```

修改为：

```csharp
var items = await _context.Items.ToListAsync();
var newItem = items.FirstOrDefault(x => x.Name.ToLower().Equals(item.Name.ToLower()));
```

这样代码将按预期运行，程序现在可以成功添加条目。

在 `return newItem.Id` 这一行设置断点，因为这段代码中有值得关注的地方。现在运行程序并添加一个条目，确保其按预期工作。创建一个条目（见图 13-7）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig7_HTML.jpg](img/491632_2_En_13_Fig7_HTML.jpg)

图 13-7

使用修复后的代码创建条目目前运行正常

当执行到断点时，监视 `newItem`，然后比较最初传入的 `item` 与你即将返回的 `newItem.Id`（参见图 13-8）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig8_HTML.jpg](img/491632_2_En_13_Fig8_HTML.jpg)

图 13-8

通过代码追踪发现，条目已被跟踪，因此无需通过获取条目并按名称查找来获取 Id

这一最新发现证实，你甚至不需要编写整个代码去获取条目，因为 EF 已经将你跟踪的条目 Id 更新为插入条目的新 Id，你可以直接返回该值。

基于此发现，将 `CreateItem` 方法修改为以下代码：

```csharp
private async Task<int> CreateItem(Item item)
{
    await _context.Items.AddAsync(item);
    await _context.SaveChangesAsync();
    if (item.Id <= 0) throw new Exception("无法按预期创建条目");
    return item.Id;
}
```

更新方法按预期工作，但你应该测试一下以确保无误。删除方法也是如此。更新和删除方法都使用 Id 进行过滤，而 Id 并未加密。

再次运行程序，确保你能单独执行 `Create`、`Update` 和 `Delete` 操作。一切正常后，再使用批处理运行创建操作。这将引出最后一个需要解决的问题。

#### 步骤 6：修复包含异步调用的批处理操作

代码中还存在另一个问题。如果你当前尝试批量更新（或创建、删除）项目，很可能会遇到以下错误：`"This connection was used with an ambient transaction. The original ambient transaction needs to be completed before this connection can be used outside of it"`（参见图 13-9）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig9_HTML.jpg](img/491632_2_En_13_Fig9_HTML.jpg)

图 13-9

事务范围与异步调用不兼容

请注意，所有代码与之前相同，因此唯一可能导致问题的代码差异在于：在使用批处理的调用中，在事务范围内多次调用了 `UpsertItem`；而在对 `UpsertItem` 方法的单次调用中，并未使用事务范围。

因此，问题似乎出在事务与异步调用的结合使用上。每当执行异步调用并出现错误时，你首先应该问自己的问题是：“*这是时序/回调错误吗？*”

为了验证这一点，在当前代码中，在获取项目的调用处（即错误发生的地方）设置一个断点，你会发现对数据库的多次调用在创建、更新或删除项目时是正常工作的。如果你花时间运行一个查询，并在从代码中调用获取项目之前等待断点，那么一切都会按预期工作，包括对数据库的调用（参见图 13-10）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig10_HTML.jpg](img/491632_2_En_13_Fig10_HTML.jpg)

图 13-10

只要在回调 `GetItems` 之前暂停（并且不要等待太久导致事务超时），调用就能正常工作并完成

因此，这显然是一个时序问题，涉及在打开新连接以运行 `GetItems` 调用之前，事务范围的完成和释放。

批量更新项目也会遇到同样的问题，批量删除项目也是如此。这三种操作都使用了事务范围。

那么，如何避免这个问题呢？

由于这是一个时序问题，并且是由在异步调用中使用事务引起的（而你知道它在同步调用中是正常的），你可以重置所有内容，并为事务使用同步操作。

幸运的是，这个问题的修复方法很简单，可能不需要你退回到旧方法。相反，只需进入 `ItemsRepo.cs` 文件，找到 `UpsertItems` 方法。修改创建事务的 `using` 语句，加入 `TransactionScopeAsyncFlowOption.Enabled` 选项，使 `using` 语句如下所示：

```csharp
using (var scope = new TransactionScope(TransactionScopeOption.Required
    , new TransactionOptions { IsolationLevel = IsolationLevel.ReadUncommitted }
    , TransactionScopeAsyncFlowOption.Enabled))
{
    // 无需其他更改
```

此外，你还需要修改 `DeleteItems` 方法中的事务，同样允许 `TransactionScopeAsyncFlowOption.Enabled` 配置：

```csharp
public async Task DeleteItems(List<int> itemIds)
{
    using (var scope = new TransactionScope(TransactionScopeOption.Required
        , new TransactionOptions { IsolationLevel = IsolationLevel.ReadUncommitted }
        , TransactionScopeAsyncFlowOption.Enabled))
    {
        // 无需其他更改
```

现在，两个事务都能在其异步操作期间有效完成，你已经将数据库设置为以异步模式运行，并完成了对 `Program` 类方法（包括 `Main`）的更新。

像之前一样，运行程序几次，确保一切正常。

### 任务 6：修复一个损坏的集成测试

在结束活动之前，运行单元测试总是一个好主意。

#### 步骤 1：运行单元测试和集成测试

打开测试资源管理器，再次运行测试。你会看到由于 `GetItems` 方法中的排序被破坏而导致一个小失败（参见图 13-11）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig11_HTML.jpg](img/491632_2_En_13_Fig11_HTML.jpg)

## 图 13-11

集成测试期望的排序在重构过程中被破坏了

尽管测试不多，但这次失败表明系统可能依赖于 `GetItems` 方法预期的排序。

为了使测试通过，返回到 `InventoryDatabaseLayer` 项目中的 `ItemsRepo` 类，修改 `GetItems` 方法，采用与 `GetItemsWithGenresAndCategories` 方法类似的方式：

```csharp
public async Task<List<Item>> GetItems()
{
    var result = await _context.Items.Include(x => x.Category)
        .Where(x => !x.IsDeleted)
        .ToListAsync();
    return result.OrderBy(x => x.Name).ToList();
}
```

再次运行测试。它们现在应该按预期通过了。

## 活动 13-1 总结

在本活动中，你学习了如何重构整个项目以使用异步操作。通过这样做，你利用了现代架构中多线程的强大功能，并使你的解决方案能够尽可能高效地运行。

通过切换到 `async/await` 并使用异步数据库调用，你还沿途了解了一些其他问题。你看到的一个问题是，在某些地方，客户端必须先解密数据，然后才能进行过滤。这对于所有对加密数据库的调用来说都是普遍情况，但在处理异步调用时变得尤为明显。

此外，你还了解到，将事务与异步调用结合使用可能是一个棘手的操作，但通常可以通过在事务中使用 `TransactionScopeAsyncFlowOption.Enabled` 选项来解决。

你学到的最后一点是，虽然使用单元测试和集成测试是良好的实践，并且测试能正确暴露许多问题，但使用不如实际部署环境健壮或相同的目标数据库进行集成测试，可能会导致对事情按预期工作的虚假安全感。因此，即使进行了良好的单元测试和集成测试，确保对解决方案进行充分测试始终是一个好主意。

## 活动 13-2：多个数据库上下文

在本章的第二个活动中，你将利用一个共享的数据库上下文来实现一个潜在的单点登录（SSO）解决方案，该方案将管理用户身份。为了简化此操作，你将创建一个新的 Web 解决方案，并在首先建立身份数据库后，将库存上下文集成到该解决方案中。

### 任务 0：准备工作

本活动将利用上一个活动末尾的数据库解决方案 `EFCore_Activity13-1_FinalFiles`，并将其用于一个新的 Web 项目中，该项目已设置为包含一个独立的数据库连接来管理身份验证。为简洁起见，本书不再赘述如何重新设置这些步骤，而是简要描述你需要构建的内容。

首先，你需要一个面向 .Net 65 框架的 ASP.Net MVC Web 解决方案，并确保在创建过程中启用了应用程序内部管理的身份验证。为了节省时间，这里提供了两个版本的起始文件（此外，在第 6 章中也创建了一个类似的项目，你可以参考该章节获取更多信息）。如果你想添加自己随每个活动构建的数据库库，请获取 `EFCore_Activity13-2_WebOnly_StarterFiles`。如果你只想使用已包含数据库解决方案的默认版本文件，则获取 `EFCore_Activity-13-2_AllFiles_StarterFiles`。如果选择仅 Web 版本，则需要手动将你的数据库库层次结构导入到解决方案中。

此外，如果你自行构建版本，请确保在主项目 `EFCore_Activity1302` 中添加对 `InventoryBusinessLayer` 的项目引用。最后，将默认数据库的名称更改为类似 `CorporateSSOIdentityDb` 的名称。

无论你如何开始，**不要**在进入活动之前运行任何迁移。确保项目在继续之前能够正常运行（但暂时不要尝试注册用户）。

### 任务 1：将两个上下文注入解决方案，并了解如何处理多个上下文

此时，你已拥有完整版本的起始文件（即上一个活动结束时在新 Web 解决方案中创建的文件），或者已将你的解决方案导入到一个默认的 Web 项目中。现在，你可以开始处理多个数据库上下文了。

#### 步骤 1：将 `InventoryDbContext` 注入 Web 解决方案

要开始使用多个上下文，首先必须确保两个上下文都可用。打开 `EFCore_Activity1302` Web 项目，找到 `Startup.cs` 文件及其中的 `ConfigureServices` 方法。注意，当前正在使用一个 `ApplicationDbContext`，这是身份验证上下文。如果你查看 `appsettings.json` 文件，会发现它将被配置为 `ConfigureServices` 方法中列出的 `DefaultConnection`，并指向名为 `CorporateSSOIdentityDb` 的数据库。

除了这个上下文之外，你还需要注入 `InventoryDbContext`。为此，请在 `Startup.cs` 文件的 `ConfigureServices` 方法中，在调用 `services.AddDatabaseDeveloperPageExceptionFilter();` 之前添加以下代码行：

```csharp
services.AddDbContext<InventoryDbContext>(options =>
    options.UseSqlServer(
        Configuration.GetConnectionString("InventoryManagerConnection")));
```

这需要在文件顶部添加 using 语句 `using EFCore_DbLibrary;`。

除了 `Startup` 类的 `ConfigureServices` 方法中的代码外，你还需要在配置文件中添加连接字符串，其键名为代码中刚刚定义的 `InventoryManagerConnection`。

打开 `EFCore_Activity1302` 项目中的 `appsettings.json` 文件。在该文件中，通过复制 `DefaultConnection` JSON 来添加第二个连接，在 `DefaultConnection` JSON 后添加一个逗号，然后粘贴副本并将名称替换为 `InventoryManagerConnection`。接着，将数据库设置为 `InventoryManagerDb` 或你在本书中一直使用的本地数据库名称（此连接字符串应映射到你在 `InventoryDataMigrator` 应用程序中使用的数据库）。假设你还启用了加密，请不要忘记在连接字符串中设置 `Column Encryption Setting=Enabled`。最终，你的 `ConnectionStrings` 部分应类似于以下代码：

```json
"ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=CorporateSSOIdentityDb;Trusted_Connection=True;MultipleActiveResultSets=true",
    "InventoryManagerConnection": "Server=localhost;Database=InventoryManagerDb;Trusted_Connection=True;MultipleActiveResultSets=true;Column Encryption Setting=Enabled"
},
```

请特别注意 `InventoryManagerConnection` 的数据库名称。在 `AllFiles` 起始文件中，数据库名称会附加活动编号 1302。如果你为每个活动使用单独的数据库，则需要修改上述连接，使用 `Database=InventorymanagerDb1302`，以确保连接映射到与起始文件中 `InventoryDataMigrator` 项目相同的数据库。如果你在整个活动中使用自己的单一数据库，并且为本活动使用了起始文件，则可能需要修改 `InventoryDataMigrator` 项目，使其指向你的单一数据库。

#### 步骤 2：运行身份验证的初始迁移并确保不存在待处理的迁移

此时，如果你尚未将代码放入本地 Git 仓库，我建议你这样做，以防下一步操作出现混乱。此外，如果在完成后续几个步骤后，你有一些不想保留的残留文件，这样做也更容易重置和清理。

由于身份验证上下文从未被迁移过，你需要执行此操作。如果你运行网站并尝试注册，它会提示你需要运行迁移。如果只有一个上下文，你很可能只需点击那个按钮即可。不过，如果你恰好在该页面上，现在不要这样做。

如果你在本地机器上打开 SSMS，目前你甚至不会看到 `CorporateSSOIdentityDb` 的数据库（见图 13-12）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig12_HTML.jpg](img/491632_2_En_13_Fig12_HTML.jpg)

**图 13-12** 当前本地机器上没有 `CorporateSSOIdentityDb` 的数据库

打开 PMC 并选择默认项目为网站解决方案 `EFCore_Activity1302`。在 PMC 中，运行命令 `update-database`。会发生什么？你会收到一个错误，因为解决方案无法决定使用哪个数据库上下文，因此它会明确告诉你：*找到了多个 DbContext。请指定要使用哪一个……*（见图 13-13）。那么如何解决呢？

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig13_HTML.jpg](img/491632_2_En_13_Fig13_HTML.jpg)

**图 13-13** 当存在多个数据库上下文时，必须在 PMC 中运行命令时指定要使用的上下文

错误提示说，对于 `PowerShell` 命令要使用 `-Context` 参数，对于 `dotnet` 命令要使用 `--context` 参数。对于 PMC 来说，最好的解决方案是使用 PowerShell 命令 `update-database -Context`，并按名称指向身份验证上下文，如下所示：

```
update-database -Context ApplicationDbContext
```

运行该命令，将身份验证的上下文迁移到本地机器上的数据库中。这应该能成功，并且你会得到一个包含所有 ASPNet 身份验证表的新数据库（请查看图 13-14）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig14_HTML.jpg](img/491632_2_En_13_Fig14_HTML.jpg)

**图 13-14** 当指定上下文后，数据库被生成，并应用迁移以按预期设置身份验证表

如果你使用的是入门文件，并且本次操作指向一个新数据库（例如 `InventoryManagerDb1302`），请确保完成以下步骤。如果你使用的是现有数据库，并且你的 `InventoryManagerDb` 是最新的，请跳到步骤 3。

对于使用入门文件并以 `InventoryManagerDb1302` 作为数据库运行的用户，请针对 `InventoryManagerDb` 上下文运行相同的更新命令：

```
update-database -Context InventoryDbContext
```

更新数据库后，右键单击 `InventoryDataMigrator` 项目，选择 `调试` ➤ `启动新实例`。这将会成功，因为该项目中没有引用多个数据库。

当该操作完成后，使用 SSMS，通过 `InventoryDataMigrator` 项目中的自定义脚本 `MapCategories.sql` 将你的 `Items` 映射到 `Categories`。

#### 步骤 3：运行程序并确保可以注册用户并以该用户身份登录

要完成第一个任务，请确保你可以使用注册的用户登录。运行程序，当网页出现时，使用右上角的链接注册一个用户（见图 13-15）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig15_HTML.jpg](img/491632_2_En_13_Fig15_HTML.jpg)

**图 13-15** 使用该链接注册新用户

输入一个有效的电子邮件地址，例如 `test@example.com`，以及一个超级安全的密码，例如 `Password#1`（显然，这并不安全，也没有使用有效的电子邮件，但对于本次操作来说没问题）。注册完成后，**极其重要**的一点是，你需要点击名为 `验证电子邮件` 的链接。在现实世界中，你会发送一封电子邮件，用户点击链接来验证电子邮件是否有效。在这里，你只需点击该链接即可登录（请查看图 13-16）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig16_HTML.jpg](img/491632_2_En_13_Fig16_HTML.jpg)

**图 13-16** 确保通过点击链接确认你的电子邮件以完成注册

你会看到一个空白页面，上面写着 *确认电子邮件*，并有一条绿色信息消息显示 *感谢您确认您的电子邮件*，在这种情况下，这意味着你实际上已经确认了你的电子邮件。

接下来，点击 `登录`，因为你现在需要登录你的用户，即使你刚刚注册并验证了电子邮件。

输入你的登录凭据。成功后，你会在屏幕右上角看到一条欢迎消息，如图 13-17 所示。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig17_HTML.jpg](img/491632_2_En_13_Fig17_HTML.jpg)

**图 13-17** 用户已登录，浏览器右上角显示欢迎消息

最后，通过运行以下查询来检查数据库，确保用户已创建：

```
SELECT * FROM AspNetUsers
```

顺便提一下，如果你无法登录，请运行同样的查询，确保你有一个用户，并确保 `EmailConfirmed` 字段设置为 1。如果你没有按照指示点击链接，`EmailConfirmed` 可能为 0，用户将无法登录。图 13-18 显示了预期的结果。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig18_HTML.jpg](img/491632_2_En_13_Fig18_HTML.jpg)

**图 13-18** 该查询显示了身份验证数据库中所有已注册的用户

### 任务 2：搭建类别页面

由于这不是一本关于 Web 开发的书，本次操作将以能够管理 `Category` 信息而结束。这将需要通过网站来管理 `Category` 对象。

#### 步骤 1：搭建类别详情脚手架

右键单击 `EFCore_Activity1302` 项目中的 `Controllers` 文件夹，然后选择 `添加` ➤ `控制器`（为清晰起见，请参见图 13-19）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig19_HTML.jpg](img/491632_2_En_13_Fig19_HTML.jpg)

图 13-19：向项目中添加一个将被搭建的新控制器

如果创建控制器的选项呈灰色，请确保当前未运行该项目。项目运行时无法创建新控制器。

当对话框出现时，选择 `使用 Entity Framework 的 MVC 控制器(含视图)`，然后点击 `添加` 按钮（见图 13-20）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig20_HTML.jpg](img/491632_2_En_13_Fig20_HTML.jpg)

图 13-20：继续使用 EF 添加 MVC 控制器

在下一个对话框中，选择 `CategoryDetail` 对象作为模型类，并使用 `InventoryDbContext` 作为数据上下文类。其他所有选项保持默认，并确保 `控制器` 名称为 `CategoryDetailsController`（为清晰起见，请参见图 13-21）。使用 `添加` 按钮来搭建解决方案。这需要一两分钟才能完成，但应该不会遇到错误。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig21_HTML.jpg](img/491632_2_En_13_Fig21_HTML.jpg)

图 13-21：搭建 `CategoryDetails` 将生成用于显示数据的代码和视图

完成后，你将得到一个包含针对 `CategoryDetails` 进行 CRUD 操作方法的 `CategoryDetailsController`。你还会得到一个 `Views` 文件夹，其中包含一个 `CategoryDetails` 子文件夹，并且这些视图的名称将与控制器中的方法名称相匹配。

然而，你可能还会注意到，该项目直接引用了上下文。虽然你可以这样做，但你很可能希望使用之前构建的服务层，并且希望使用 `CategoryDetailDto` 对象（作为视图模型）而不是 `CategoryDetail` 对象。使用服务层会增加项目的复杂性，但在实际的商业项目中，这将是一个更好的解决方案。连接服务层超出了本书的范围，但如果你想达到那个层次，项目中几乎提供了所有你需要的东西。

#### 步骤 2：运行解决方案并查看输出

现在脚手架搭建已完成，运行解决方案。通过在浏览器路径中输入 `CategoryDetails` 导航到 `CategoryDetails` 控制器的 Index 视图。如果你已播种了数据，你应该会在列表视图中看到类别详情（见图 13-22）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig22_HTML.jpg](img/491632_2_En_13_Fig22_HTML.jpg)

图 13-22：类别详情按预期显示

你可以尝试创建新条目或进行编辑，但由于用户 ID 未映射，你很可能会遇到错误。

这里的另一个问题是，此类别详情与一个类别以一对一关系紧密耦合，并且不允许同时创建一个新类别，因此还有很多工作要做。

### 步骤 3：删除 `CategoryDetails` 并添加 `Categories`

停止程序，然后你可以选择删除生成的 `CategoryDetails` 控制器和视图（在本书范围内，这些代码永远无法完全正常工作）。为完整起见，这些代码将保留在最终的解决方案文件中，但请注意，创建/编辑/修改类别详情的功能将无法使用。

重复前面的步骤来添加一个新的控制器，但这次添加 `Category` 对象。名称应保持默认的 `CategoriesController`。

完成后，你应该会得到一个 `CategoriesController` 以及映射到该类别控制器所有方法的视图。

尽管授权超出了本书的范围，但身份验证足够简单，这样做将确保只有登录用户才能修改数据（你还应该了解角色，并使用授权来确保只有正确的登录用户才能修改数据，而不仅仅是任何登录用户）。

在 `CategoriesController` 的顶部，添加以下特性：

```
[Authorized]
```

你还需要添加 using 语句 `using Microsoft.AspNetCore.Authorization;`。添加此特性将要求访问这些路由的任何用户都必须登录（见图 13-23）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig23_HTML.jpg](img/491632_2_En_13_Fig23_HTML.jpg)

图 13-23：当 `Authorize` 特性添加到控制器时，用户必须经过身份验证

有了经过授权的用户，在 .Net Web 应用程序中获取用户 ID 就很容易了。

将 `CategoriesController` 的私有变量和构造函数更改为以下内容：

```
private readonly InventoryDbContext _context;
private readonly UserManager _userManager;
public CategoriesController(InventoryDbContext context, UserManager userManager)
{
    _context = context;
    _userManager = userManager;
}
```

将 using 语句 `using Microsoft.AspNetCore.Identity;` 添加到类的顶部。

在 Create 的 POST 方法中，添加以下代码：

```
if (ModelState.IsValid)
{
    var userId = _userManager.GetUserId(HttpContext.User);
    category.CreatedByUserId = userId;
    _context.Add(category);
```

图 13-24 清晰地展示了这段新代码。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig24_HTML.jpg](img/491632_2_En_13_Fig24_HTML.jpg)

图 13-24：用于获取用户 ID 的代码在创建新类别的 POST 方法中使用

运行应用程序，并确保你已退出任何已登录的用户。尝试导航到 `/Categories` 页面。你应被重定向到登录页面，这证明你必须经过授权。图 13-25 显示了预期的页面。另请注意，URL 中的路由包含重定向回 Categories 页面的信息。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig25_HTML.jpg](img/491632_2_En_13_Fig25_HTML.jpg)

图 13-25：未经身份验证的用户无法修改类别

当你成功登录后，你将被重定向到类别页面，如图 13-26 所示。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig26_HTML.jpg](img/491632_2_En_13_Fig26_HTML.jpg)

图 13-26：登录后，类别索引按预期显示

添加一个新类别，例如 `Appliances`。由于模型将首先对用户 ID 进行验证，请在字段中输入任意字符串。图 13-27 显示了尝试创建新类别的过程。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig27_HTML.jpg](img/491632_2_En_13_Fig27_HTML.jpg)

图 13-27：在正确的用户身份验证下，添加新类别可以正常工作

确保创建该类别——你应该能够毫无错误地完成此操作——然后你的 `UserId` 应作为创建者存储在数据库中。

查看 `Categories` 数据库表以确认新类别（见图 13-28）。使用之前的查询在企业登录数据库中验证您的用户 ID，然后使用以下查询验证您的新类别：

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig28_HTML.jpg](img/491632_2_En_13_Fig28_HTML.jpg)

图 13-28

类别已按预期存入数据库

```
SELECT * FROM Categories
```

如前所述，此解决方案远未达到生产就绪状态。除了 `Categories` 之外，它并未完全连接其他功能，也没有通过角色实现良好的授权机制。此外，所有完整模型都应替换为作为 DTO 的视图模型。所有数据库调用都应通过服务层进行，而不是直接针对上下文。

使 Web 解决方案完全运行并达到生产就绪状态远超本书范围，但您已经证明可以在同一解决方案中针对多个数据库上下文进行工作。

## 任务 3：确保扎实掌握数据库上下文知识

至此，您已掌握大量工具，能够按照当前设计推进稳健的 Web 和数据库解决方案。

对于最后这个任务，您只需快速进行模型更改，并确保在存在多个数据库上下文时，能够完全掌握迁移和工具的使用。

在开始活动的最后部分之前，我建议您将所有更改检入本地 GIT 仓库，以防后续出现问题。

### 步骤 1：添加新迁移

要开始最后这个任务，请在 `InventoryModels` 项目中添加一个名为 `Manufacturer.cs` 的新类文件。在该文件中添加以下代码：

```
public class Manufacturer : FullAuditModel
{
    public string Name { get; set; }
}
```

为了创建非空迁移，您还需要在 `EFCore_DbLibrary` 项目的 `InventoryDbContext.cs` 文件中添加以下内容：

```
public DbSet<Manufacturer> Manufacturers { get; set; }
```

完成上述操作后，即可添加新迁移。尽管这属于库存数据库库，但您仍需处理多个上下文。因此，请返回 PMC，确保已选中 `EFCore_DbLibrary` 项目，然后运行以下命令：

```
add-migration add-manufacturer-entity -Context InventoryDbContext
```

您可能会看到关于为 decimal 属性指定类型的警告。对于本活动，请忽略这些警告。

请注意，迁移已生成到您期望的位置，并且您也获得了预期的迁移代码（见图 13-29）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig29_HTML.jpg](img/491632_2_En_13_Fig29_HTML.jpg)

图 13-29

迁移按预期生成

您可能会看到关于数据库中 decimal 属性精度的警告。这虽然不理想，但不会对我们的项目造成任何问题。要消除这些错误，您可以在 `OnModelCreating` 方法中使用 FluentAPI 为列指定显式类型和定义精度。

### 步骤 2：更新数据库

完成上一步的迁移后，在 PMC 仍指向 `DbLibrary` 项目的情况下，运行以下命令：

```
update-database -Context InventoryDbContext
```

这将更新数据库。使用 SSMS 查看表，确保正确的数据库已在本地被修改（见图 13-30）。

![../images/491632_2_En_13_Chapter/491632_2_En_13_Fig30_HTML.jpg](img/491632_2_En_13_Fig30_HTML.jpg)

图 13-30

数据库更新已按预期应用于正确的数据库

### 步骤 3：回滚迁移

由于您实际上并不需要这个表，这只是一个演示如何轻松处理多个上下文的练习，请在当前迁移列表中找到目标迁移，即您希望在刚应用的迁移之前保留的最后一个迁移。找到该特定迁移后，运行类似以下命令，但请务必将实际迁移名称替换为您自己的确切迁移名称：

```
update-database -Context InventoryDbContext -Migration 20210515165148_update-itemname-type-to-varchar.
```

迁移应用完成后，请确保该表已从库存数据库中删除，然后继续删除`InventoryDbContext`中的模型和引用，以便未来的迁移不再需要此迁移（最终文件将仅注释掉此代码）。

#### 步骤 4：删除迁移

回滚迁移后，运行以下命令删除迁移：

```
remove-migration -Context InventoryDbContext
```

这将删除更改和迁移。再次强调，您需要至少注释掉或删除`InventoryDbContext`的`DbSets`列表中添加的类型，以免将来出现残留的必需迁移。

## 活动 13-2 总结

在本活动中，您学习了如何处理多个数据库上下文。您通过生成一个模拟的企业单点登录数据库（使用内置的 ASP.Net 身份管理来管理用户）实现了这一点。然后，您将库存数据库解决方案引入项目，以利用已编写的现有代码，并模拟在同一项目中集成多个数据库的一种可能方式。

通过本活动，您还了解了在使用多个数据库时，成功运行和处理代码优先迁移所需的命令。

## 章节总结

在本章中，您学习了如何创建异步数据库操作，以及如何处理多个数据库上下文。

### 重要要点

完成本章学习后，您应掌握以下内容：

*   `Async/await`。
*   异步数据库操作。
*   进一步理解客户端在加密列上过滤数据前需要解密数据的原因。
*   使用`TransactionScopeAsyncFlowOption.Enabled`选项来辅助异步数据库调用中的事务。
*   在处理多个上下文时，在 PMC 中使用`-Context`标志。
*   上下文无需位于同一项目中即可在项目中使用。

### 结语

随着您阅读本书的深入，您已经学到了大量关于如何使用实体框架（特别是`EFCore5`）的知识。

您已经掌握了主要的动态组件，并且还了解了一些稳健开发的方案。

在下一章中，您将学习`EFCore5`版本中与`EFCore`相关的一些新特性（最后一章将深入探讨`EFCore6`）。