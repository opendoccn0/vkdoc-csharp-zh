# 8. 通过代码创建和操作文档

事情开始步入正轨。我们的 Web API 项目已经启动并运行了 Swagger，因此我们可以查看各个端点。同时，该项目也已成功连接到我们的 Atlas 集群，并能够列出数据库的名称。

在本章中，我们将探讨几个激动人心的话题。目标是稍微重构代码，使你能够在集群中插入、查询、更新和删除文档，并且能够以我们熟悉的方式处理这些数据——即使用代表文档字段的类（也称为模型）。除此之外，我们还将创建一个服务，作为与 Atlas 集群通信的信使，使用我们在上一章中设置的 MongoDB 驱动程序。

## 添加模型

我们首先要做的是创建模型，该模型将在代码中本地表示我们的文档。我们将使用一个带有一些附加属性的标准 C# 类来实现这一点。正如我在第 6 章中提到的，我喜欢游戏，因此我们将创建一个代表游戏的模型。

1.  在项目的根目录下创建一个名为 `Models` 的文件夹。

2.  在此文件夹中创建一个名为 `Game.cs` 的新 C# 类。

3.  将以下 `using` 语句添加到类文件的顶部：

    ```
    using MongoDB.Bson.Serialization.Attributes;
    using MongoDB.Bson;
    using System.ComponentModel.DataAnnotations;
    ```

4.  在新类中添加以下内容：

    ```
    [BsonId]
    [BsonRepresentation(BsonType.ObjectId)]
    public string? Id { get; set; } = String.Empty;
    [Required]
    public string Name { get; set; }
    [Required]
    public decimal Price { get; set; }
    [Required]
    public string Category { get; set; }
    ```

这些附加在常规 C# 属性之上的属性来自 MongoDB 驱动程序，允许在 C# 类和 MongoDB 文档之间自动进行序列化和反序列化，包括处理不同的数据类型。

`[BsonId]` 让驱动程序知道这将用作文档中的 `_id` 字段，即唯一标识符或主键。

`[BsonRepresentation(BsonType.ObjectId)]` 是驱动程序帮助我们映射数据类型的第一个实例。`ObjectId` 是 MongoDB 用于其 `_id` 字段的数据类型，但这并不是 C# 中可用的数据类型。因此，通过使用此属性，可以使用受支持的字符串数据类型，而无需在我们的应用程序中处理任何类型转换或强制转换。

某些字段还被标记为 `[Required]`，其作用正如其名。这意味着我们可以决定某个字段是否应始终具有值，从而防止在代码中创建没有填充这些值的对象。

## 创建服务

尽管对于像这样的示例来说，整个服务类可能显得多余，但随着应用程序变得越来越复杂，它会非常有用，因此我们将添加一个服务类，以便你有一个坚实的基础，将来可以在此基础上进行扩展。

1.  在项目的根目录下创建一个名为 `Services` 的文件夹。

2.  在此文件夹中创建一个名为 `GamesDatabaseService.cs` 的新 C# 类。

3.  在类的顶部添加以下 `using` 语句：

    ```
    using BeginningMongoDBAtlasDotNet.Models;
    using MongoDB.Driver;
    ```

    注意：你可能需要调整第一个 `using` 语句以匹配你的项目名称。

4.  在类中添加 `private readonly IMongoCollection<Game> _games;`。这将保存我们的游戏列表。

5.  将以下内容粘贴到类中，替换文件中任何现有的构造函数方法：

    ```
    public GamesDatabaseService(string connectionString)
    {
        var mongoDBClient = new MongoClient(connectionString);
        var database = mongoDBClient.GetDatabase("GamesDB");
        _games = database.GetCollection("Games");
    }
    ```

其中一些代码看起来与第 7 章中的代码类似，因为它执行相同的操作：初始化与数据库的连接。但是，这次连接字符串是传递给构造函数的，而不是硬编码的。

## 更新以使用服务

在我们继续为服务类添加更多功能以实现不同的创建、读取、更新和删除方法之前，我们希望更新 `Program.cs` 文件以开始使用这个新类。

1.  在 `Program.cs` 中，保留 `connectionString` 变量行，但删除第 7 章中创建 MongoDB 客户端、获取数据库列表以及使用 `foreach` 循环打印所有数据库名称的其他代码。每个文件的完整代码将在本章末尾提供。

2.  在 `// Add services to the container` 注释之后，但在对 `builder` 对象的任何其他调用之前，添加以下代码行：

    ```
    builder.Services.AddSingleton(new GamesDatabaseService(connectionString));
    ```

这是我们需要对该文件进行的唯一更改，这很棒。但这意味着该服务现在可以从其他地方调用。通过将其添加为单例服务，它只会被创建一次。这是理想的选择，因为我们只需要一个与 Atlas 通信的客户端实例。

## 向服务添加创建方法

我们现在准备开始向新的游戏数据库服务添加方法，首先添加一个用于在数据库中创建新文档的方法。值得庆幸的是，MongoDB 驱动程序使这变得非常简单。我们将利用两种可用的方法：一次创建一个文档或一次创建多个文档。

1.  在 `GamesDatabaseService.cs` 中，在构造函数之后添加行 `public void CreateOne(Game game) => _games.InsertOne(game);`。这接受一个游戏对象并将其传递给 `InsertOne` 方法。正如我们之前所学，驱动程序会自动处理 C# 对象和 MongoDB 文档之间的映射。

2.  在前一行下方，添加 `public void CreateMany(Game[] games) => _games.InsertMany(games);`。这接受一个游戏对象数组并插入它们，驱动程序同样能够处理如何执行此操作。

## 向服务添加读取方法

因此，我们能够添加新文档，但是如何读取现有文档呢？嗯，这也非常简单！我们可以在这里添加两个方法：一个用于从集合中检索所有游戏文档，另一个用于获取单个文档。

1.  在创建方法下方，添加 `public List<Game> Get() => _games.Find(game => true).ToList();`，这将获取所有文档并将其转换为列表。`Find` 接受一个过滤器来帮助识别你想要的内容，因此通过传递 `true`，我们请求所有文档。

2.  在其下方，添加 `public Game GetOne(string id) => _games.Find(game => game.Id == id).FirstOrDefault();`，它使用传递的 `id` 作为过滤器。

## 向服务添加更新方法

我们现在可以创建和读取文档，这很好，但能够更新现有文档也很重要。

1.  在我们之前的方法下方，添加 `public void UpdateOne(string id, Game updatedGame) => _games.ReplaceOne(game => game.Id == id, updatedGame);`。这次它接受两个参数：我们要更新的文档的 `id` 和新的更新后的游戏对象。然后，`ReplaceOne` 方法使用过滤器来标识要更新的文档，然后使用新文档替换它。

## 向服务添加删除方法

1.  最后，我们来处理删除操作。这段代码会略有不同，因为我们将引入驱动程序、构建器和筛选器提供的一些强大功能。

2.  将以下代码添加到你的服务类中：

    ```
    public void DeleteOne(string id)
    {
        FilterDefinition filter = Builders.Filter.Eq("_id", id);
        _games.DeleteOne(filter);
    }
    ```

我们本可以使用之前用于删除的相同模式，即调用 `DeleteOne` 并传入要删除文档的 `id`。但在执行更复杂的查询时，构建器和筛选器非常强大，所以这似乎是介绍它们的好时机。

`Builders` 是一个静态辅助类，提供了多种静态方法来帮助构建查询，包括筛选器、投影和排序。在上述代码中，我们在 `FilterDefinition` 构建器中使用 `.Eq` 来匹配文档中的 `_id` 字段和传入的 `id`。但还有许多其他可用的筛选器，包括大于等于、小于等于、用于 GeoJSON 数据的地理位置邻近查询等等。

## 创建控制器

我们已经有了与 Atlas 通信的服务，但由于我们使用控制器来定义 API 的路由，因此需要为 Games 创建控制器，并添加调用服务类的新端点。

1.  创建一个名为 `Controllers` 的新文件夹。
2.  在该文件夹中，添加一个名为 `GamesController.cs` 的新类。
    如果你使用的是 Visual Studio 2022 进行后续操作，可以在创建新类时使用 `API 控制器 - 空` 模板，从而跳过步骤 21 到 23。
3.  将现有的 `using` 语句替换为以下内容，如果你的项目名称不同，请相应更新：
    ```
    using beginning_mongodb_atlas_dotnet.Models;
    using beginning_mongodb_atlas_dotnet.Services;
    using Microsoft.AspNetCore.Mvc;
    ```
4.  在类定义上方添加以下特性：
    ```
    [Route("api/[controller]")]
    [ApiController]
    ```
5.  更新类，使其继承自 `ControllerBase`。现在它应该看起来像这样：`public class GamesController : ControllerBase`。
6.  为 `GamesDatabaseService` 的实例创建一个变量：
    `private readonly GamesDatabaseService _gameService;`
7.  创建一个以 `GamesDatabaseService` 对象为参数的构造函数：
    ```
    public GamesController(GamesDatabaseService gamesService)
    {
    _gameService = gamesService;
    }
    ```
    这个 `gamesService` 对象将自动可用，因为我们之前在 `Program.cs` 中添加了一个单例实例。
    现在，我们开始为在服务类中添加的每个 CRUD 操作添加端点。
8.  添加以下代码，为获取一个游戏文档添加路由，该路由使用 `HttpGet` 特性：
    ```
    [HttpGet]
    public ActionResult> Get() =>
    _gameService.Get();
    ```
9.  添加以下代码，它对 `id` 长度设置了一些规则，并为路由指定了一个名称，以区别于之前同名的方法：
    ```
    [HttpGet("{id:length(24)}", Name = "GetGame")]
    public ActionResult Get(string id)
    {
    var game = _gameService.GetOne(id);
    if (game == null)
    {
    return NotFound();
    }
    return game;
    }
    ```
    这个端点用于按 `id` 获取单个游戏。它还包含一些错误处理，以防该 `id` 对应的游戏文档不存在。
    现在我们继续为创建方法添加端点。
10. 添加以下代码，用于插入单个游戏文档：
    ```
    [HttpPost("CreateOne")]
    public ActionResult Create(Game game)
    {
    _gameService.CreateOne(game);
    return Ok();
    }
    ```
11. 在其下方添加以下代码，用于一次插入多个游戏文档：
    ```
    [HttpPost("CreateMany")]
    public ActionResult CreateMany(Game[] games)
    {
    _gameService.CreateMany(games);
    return Ok();
    }
    ```
    还剩两个端点。接下来是更新。
12. 添加以下更新代码：
    ```
    [HttpPut()]
    public IActionResult Update([FromQuery]string id, Game gameIn)
    {
    var game = _gameService.GetOne(id);
    if (game == null)
    {
    return NotFound();
    }
    _gameService.UpdateOne(id, gameIn);
    return NoContent();
    }
    ```
    这与之前的代码功能类似。现在我们可以继续添加最后一个路由，即删除。
13. 添加以下删除端点的代码：
    ```
    [HttpDelete("{id:length(24)}"),]
    public IActionResult DeleteOne(string id)
    {
    var game = _gameService.GetOne(id);
    if (game == null)
    {
    return NotFound();
    }
    _gameService.DeleteOne(game.Id);
    return NoContent();
    }
    ```

## 最终代码

我们添加了一些新类并编辑了现有类，以下是每个文件现在的代码。

### Program.cs

```
using BeginningMongoDBAtlasDotNet.Services;
var builder = WebApplication.CreateBuilder(args);
// 从 appsettings 中获取连接字符串，该字符串在 builder 的 Configuration 中可用
var connectionString = builder.Configuration["GamesDatabaseSettings:ConnectionString"];
// 向容器添加服务。
builder.Services.AddSingleton(new GamesDatabaseService(connectionString));
builder.Services.AddControllers();
// 了解有关配置 Swagger/OpenAPI 的更多信息，请访问 https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
var app = builder.Build();
// 配置 HTTP 请求管道。
if (app.Environment.IsDevelopment())
{
app.UseSwagger();
app.UseSwaggerUI();
}
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### Game.cs

此类位于名为 `Models` 的文件夹内。

```
using MongoDB.Bson.Serialization.Attributes;
using MongoDB.Bson;
using System.ComponentModel.DataAnnotations;
namespace BeginningMongoDBAtlasDotNet.Models
{
public class Game
{
[BsonId]
[BsonRepresentation(BsonType.ObjectId)]
public string? Id { get; set; } = String.Empty;
[Required]
public string Name { get; set; }
[Required]
public decimal Price { get; set; }
[Required]
public string Category { get; set; }
}
}
```

### GamesDatabaseService.cs

此类应存在于名为 `Services` 的新文件夹内。

## GamesDatabaseService

```csharp
using BeginningMongoDBAtlasDotNet.Models;
using MongoDB.Driver;

namespace BeginningMongoDBAtlasDotNet.Services
{
    public class GamesDatabaseService
    {
        private readonly IMongoCollection<Game> _games;

        public GamesDatabaseService(string connectionString)
        {
            var mongoDBClient = new MongoClient(connectionString);
            var database = mongoDBClient.GetDatabase("GamesDB");
            _games = database.GetCollection<Game>("Games");
        }

        public void CreateOne(Game game) => _games.InsertOne(game);
        public void CreateMany(Game[] games) => _games.InsertMany(games);
        public List<Game> Get() => _games.Find(game => true).ToList();
        public Game GetOne(string id) => _games.Find(game => game.Id == id).FirstOrDefault();

        public void UpdateOne(string id, Game updatedGame) => _games.ReplaceOne(game => game.Id == id, updatedGame);

        public void DeleteOne(string id)
        {
            FilterDefinition<Game> filter = Builders<Game>.Filter.Eq("_id", id);
            _games.DeleteOne(filter);
        }
    }
}
```

### GamesController.cs

这是我们修改的最后一个文件。它应该位于名为 `Controllers` 的文件夹内。

```csharp
using BeginningMongoDBAtlasDotNet.Models;
using BeginningMongoDBAtlasDotNet.Services;
using Microsoft.AspNetCore.Mvc;

namespace BeginningMongoDBAtlasDotNet.Controllers
{
    [Route("[controller]")]
    [ApiController]
    public class GamesController : ControllerBase
    {
        private readonly GamesDatabaseService _gameService;

        public GamesController(GamesDatabaseService gamesService)
        {
            _gameService = gamesService;
        }

        [HttpGet]
        public ActionResult<List<Game>> Get() =>
            _gameService.Get();

        [HttpGet("{id:length(24)}", Name = "GetGame")]
        public ActionResult<Game> Get(string id)
        {
            var game = _gameService.GetOne(id);
            if (game == null)
            {
                return NotFound();
            }
            return game;
        }

        [HttpPost("CreateOne")]
        public ActionResult Create(Game game)
        {
            _gameService.CreateOne(game);
            return Ok();
        }

        [HttpPost("CreateMany")]
        public ActionResult CreateMany(Game[] games)
        {
            _gameService.CreateMany(games);
            return Ok();
        }

        [HttpPut()]
        public IActionResult Update([FromQuery]string id, Game gameIn)
        {
            var game = _gameService.GetOne(id);
            if (game == null)
            {
                return NotFound();
            }
            _gameService.UpdateOne(id, gameIn);
            return NoContent();
        }

        [HttpDelete("{id:length(24)}")]
        public IActionResult DeleteOne(string id)
        {
            var game = _gameService.GetOne(id);
            if (game == null)
            {
                return NotFound();
            }
            _gameService.DeleteOne(game.Id);
            return NoContent();
        }
    }
}
```

## 总结

就这样，我们通过 CRUD 操作端点搭建好了应用程序，这些端点会调用与 Atlas 交互的服务。

- 用于 C# 的 MongoDB 驱动程序让与 Atlas 集群的交互变得非常简单。
- 你可以使用 LINQ 查询与驱动程序配合。
- 这些操作可以通过单行代码实现。
- 有一个名为 `Builder` 的静态辅助类，可用于构建更复杂的查询。

我们的代码已经就位，但尚未进行测试，这正是第 9 章的内容。