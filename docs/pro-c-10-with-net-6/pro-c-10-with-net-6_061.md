# 第 20 章 ■ 使用 ADO.NET 进行数据访问

```csharp
// 处理客户 1 – 输入要移动的客户 ID
dal.ProcessCreditRisk(throwEx, 1);
Console.WriteLine("检查 CreditRisk 表中的结果");
Console.ReadLine();
```

如果你运行程序并选择抛出异常，你会发现客户的姓氏在`Customers`表中*没有*被更改，因为整个事务已被回滚。然而，如果你没有抛出异常，你会发现客户的姓氏在`Customers`表中已被更新，并且已添加到`CreditRisks`表中。

## 使用 ADO.NET 执行批量复制

当需要向数据库加载大量记录时，前面展示的方法效率会相当低下。SQL Server 有一个专门针对此场景设计的特性，称为*批量复制*，它在 ADO.NET 中通过`SqlBulkCopy`类实现。本章的这一部分将展示如何使用 ADO.NET 实现这一功能。

### 探索 SqlBulkCopy 类

`SqlBulkCopy`类有一个方法`WriteToServer()`（以及异步版本`WriteToServerAsync()`），它处理记录列表并将数据写入数据库，比编写一系列插入语句并通过`Command`对象执行它们更高效。`WriteToServer`的重载接受`DataTable`、`DataReader`或`DataRows`数组。为了保持本章的主题，你将使用`DataReader`版本。为此，你需要创建一个自定义数据读取器。

### 创建自定义数据读取器

你希望自定义数据读取器是通用的，并包含要导入的模型列表。首先在`AutoLot.Dal`项目中创建一个名为`BulkImport`的新文件夹；在该文件夹中，创建一个名为`IMyDataReader.cs`的新接口类，实现`IDataReader`，并将代码更新如下：

```csharp
namespace AutoLot.Dal.BulkImport;

public interface IMyDataReader<T> : IDataReader
{
    List<T> Records { get; set; }
}
```

接下来是实现自定义数据读取器的任务。正如你已经看到的，数据读取器有很多活动部件。对你来说，好消息是，对于`SqlBulkCopy`，你只需要实现其中一部分。创建一个名为`MyDataReader.cs`的新类，将类更新为`public`和`sealed`，并实现`IMyDataReader`。添加一个构造函数来接收记录并设置属性。

```csharp
public sealed class MyDataReader<T> : IMyDataReader<T>
{
    public List<T> Records { get; set; }

    public MyDataReader(List<T> records)
    {
        Records = records;
    }
}
```

让 Visual Studio 或 Visual Studio Code 为你实现所有方法（或者从表 20-7 之后的代码清单中复制它们），这样你就有了自定义数据读取器的起点。表 20-7 详细列出了此场景下唯一需要实现的方法。

**表 20-7.** SqlBulkCopy 的 IDataReader 关键方法

| 方法 | 含义 |
|--------|-----------------|
| `Read` | 获取下一条记录；如果还有记录则返回`true`，如果到达列表末尾则返回`false` |
| `FieldCount` | 获取数据源中的字段总数 |
| `GetValue` | 基于序号位置获取字段的值 |
| `GetSchemaTable` | 获取目标表的架构信息 |

从`Read()`方法开始，如果读取器位于列表末尾则返回`false`，如果不在列表末尾则返回`true`（并递增一个类级计数器）。添加一个类级变量来保存`List<T>`的当前索引，并像这样更新`Read()`方法：

```csharp
public class MyDataReader<T> : IMyDataReader<T>
{
    ...
    private int _currentIndex = -1;

    public bool Read()
    {
        if (_currentIndex + 1 >= Records.Count)
        {
            return false;
        }
        _currentIndex++;
        return true;
    }
}
```

每个 get 方法和`FieldCount`方法都需要对要加载的特定模型有深入了解。`GetValue()`方法（使用`Car`类）的示例如下：

```csharp
public object GetValue(int i)
{
    Car currentRecord = Records[_currentIndex] as Car;
    return i switch
    {
```



##### 第 20 章：使用 ADO.NET 进行数据访问

```csharp
0 => currentRecord.Id,
1 => currentRecord.MakeId,
2 => currentRecord.Color,
3 => currentRecord.PetName,
4 => currentRecord.TimeStamp,
_ => string.Empty,
};
```

数据库只有四个表，但这意味着你仍然需要四种不同的数据读取器变体。想象一下，如果你有一个包含更多表的真实生产数据库会怎样！你可以通过使用反射（参见[第 17 章](https://doi.org/10.1007/978-1-4842-7869-7_17)）和 LINQ to Objects（参见[第 13 章](https://doi.org/10.1007/978-1-4842-7869-7_13)）来做得更好。

添加`readonly`变量来保存模型的`PropertyInfo`值，以及一个用于保存 SQL Server 中表字段位置和名称的字典。更新构造函数以获取泛型类型的属性并初始化`Dictionary`。添加的代码如下：

```csharp
private readonly PropertyInfo[] _propertyInfos;
private readonly Dictionary<int, string> _nameDictionary;

public MyDataReader(List<T> records)
{
    Records = records;
    _propertyInfos = typeof(T).GetProperties();
    _nameDictionary = new Dictionary<int,string>();
}
```

接下来，更新构造函数以接受`SqlConnection`以及用于要插入记录的表架构和表名称的字符串，并为这些值添加类级变量。

```csharp
private readonly SqlConnection _connection;
private readonly string _schema;
private readonly string _tableName;

public MyDataReader(List<T> records, SqlConnection connection, string schema, string tableName)
{
    Records = records;
    _propertyInfos = typeof(T).GetProperties();
    _nameDictionary = new Dictionary<int, string>();
    _connection = connection;
    _schema = schema;
    _tableName = tableName;
}
```

接下来实现`GetSchemaTable()`方法。该方法检索关于目标表的 SQL Server 信息。

```csharp
public DataTable GetSchemaTable()
{
    using var schemaCommand = new SqlCommand($"SELECT * FROM {_schema}.{_tableName}", _connection);
    using var reader = schemaCommand.ExecuteReader(CommandBehavior.SchemaOnly);
    return reader.GetSchemaTable();
}
```

更新构造函数以使用`SchemaTable`构建包含目标表字段（按数据库顺序）的字典。

```csharp
public MyDataReader(List<T> records, SqlConnection connection, string schema, string tableName)
{
    ...
    DataTable schemaTable = GetSchemaTable();
    for (int x = 0; x < schemaTable?.Rows.Count; x++)
    {
        DataRow col = schemaTable.Rows[x];
        var columnName = col.Field<string>("ColumnName");
        _nameDictionary.Add(x, columnName);
    }
}
```

现在，可以使用反射信息以通用方式实现以下方法：

```csharp
public int FieldCount => _propertyInfos.Length;

public object GetValue(int i)
    => _propertyInfos
        .First(x => x.Name.Equals(_nameDictionary[i], StringComparison.OrdinalIgnoreCase))
        .GetValue(Records[_currentIndex]);
```

其余必须存在（但未实现）的方法在此列出以供参考：

```csharp
public string GetName(int i) => throw new NotImplementedException();
public int GetOrdinal(string name) => throw new NotImplementedException();
public string GetDataTypeName(int i) => throw new NotImplementedException();
public Type GetFieldType(int i) => throw new NotImplementedException();
public int GetValues(object[] values) => throw new NotImplementedException();
public bool GetBoolean(int i) => throw new NotImplementedException();
public byte GetByte(int i) => throw new NotImplementedException();
public long GetBytes(int i, long fieldOffset, byte[] buffer, int bufferoffset, int length)
    => throw new NotImplementedException();
public char GetChar(int i) => throw new NotImplementedException();
public long GetChars(int i, long fieldoffset, char[] buffer, int bufferoffset, int length)
    => throw new NotImplementedException();
public Guid GetGuid(int i) => throw new NotImplementedException();
public short GetInt16(int i) => throw new NotImplementedException();
```



`public int GetInt32(int i) => throw new NotImplementedException();`

`public long GetInt64(int i) => throw new NotImplementedException();`

`public float GetFloat(int i) => throw new NotImplementedException();`

`public double GetDouble(int i) => throw new NotImplementedException();`

`public string GetString(int i) => throw new NotImplementedException();`

`public decimal GetDecimal(int i) => throw new NotImplementedException();`

`public DateTime GetDateTime(int i) => throw new NotImplementedException();`

`public IDataReader GetData(int i) => throw new NotImplementedException();`

`public bool IsDBNull(int i) => throw new NotImplementedException();`

`object IDataRecord.this[int i] => throw new NotImplementedException();`

`object IDataRecord.this[string name] => throw new NotImplementedException();`

`public void Close() => throw new NotImplementedException();`

`public DataTable GetSchemaTable() => throw new NotImplementedException();`

`public bool NextResult() => throw new NotImplementedException();`

`public int Depth { get; }`

`public bool IsClosed { get; }`

`public int RecordsAffected { get; }`

## 执行批量复制

在 `BulkImport` 文件夹中添加一个名为 `ProcessBulkImport.cs` 的新公共静态类。添加用于处理打开和关闭连接的代码（类似于 `InventoryDal` 类中的代码），如下所示：

```csharp
private const string ConnectionString =
    @"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot;Encrypt=False;";
private static SqlConnection _sqlConnection = null;

private static void OpenConnection()
{
    _sqlConnection = new SqlConnection
    {
        ConnectionString = ConnectionString
    };
    _sqlConnection.Open();
}

private static void CloseConnection()
{
    if (_sqlConnection?.State != ConnectionState.Closed)
    {
        _sqlConnection?.Close();
    }
}
```

`SqlBulkCopy` 类需要表名（以及架构名，如果不同于 `dbo`）来处理记录。创建新的 `SqlBulkCopy` 实例（传入连接对象）后，设置 `DestinationTableName` 属性。然后，创建一个新的自定义数据读取器实例，该实例持有要批量复制的列表，并调用 `WriteToServer()`。`ExecuteBulkImport` 方法如下所示：

```csharp
public static void ExecuteBulkImport<T>(IEnumerable<T> records, string tableName)
{
    OpenConnection();
    using SqlConnection conn = _sqlConnection;
    SqlBulkCopy bc = new SqlBulkCopy(conn)
    {
        DestinationTableName = tableName
    };
    var dataReader = new MyDataReader<T>(records.ToList(), _sqlConnection, "dbo", tableName);
    try
    {
        bc.WriteToServer(dataReader);
    }
    catch (Exception ex)
    {
        //此处应进行相应处理
    }
    finally
    {
        CloseConnection();
    }
}
```

## 测试批量复制

回到 `AutoLot.Client` 项目中，在 `Program.cs` 文件中添加一个名为 `DoBulkCopy()` 的新方法。创建一个 `Car` 对象列表，并将其（以及表名）传入 `ExecuteBulkImport()` 方法。其余代码用于显示批量复制的结果。

```csharp
void DoBulkCopy()
{
    Console.WriteLine(" ************** 执行批量复制 ************** ");
    var cars = new List<Car>
    {
        new Car() {Color = "Blue", MakeId = 1, PetName = "MyCar1"},
        new Car() {Color = "Red", MakeId = 2, PetName = "MyCar2"},
        new Car() {Color = "White", MakeId = 3, PetName = "MyCar3"},
        new Car() {Color = "Yellow", MakeId = 4, PetName = "MyCar4"}
    };
    ProcessBulkImport.ExecuteBulkImport(cars, "Inventory");
    InventoryDal dal = new InventoryDal();
    List<CarViewModel> list = dal.GetAllInventory();
    Console.WriteLine(" ************** 所有汽车 ************** ");
    Console.WriteLine("CarId\tMake\tColor\tPet Name");
    foreach (var itm in list)
    {
        Console.WriteLine(
            $"{itm.Id}\t{itm.Make}\t{itm.Color}\t{itm.PetName}");
    }
    Console.WriteLine();
}
```

虽然添加四辆新车并不能充分体现使用 `SqlBulkCopy` 类的工作价值，但想象一下要加载*数千*条记录的场景。我曾为客户做过这样的操作，加载时间仅需几秒钟，而逐条循环处理每条记录则需要数小时！与 .NET 中的一切一样，这只是工具箱中的又一件工具，在最适合的时候使用它。

#### 总结



