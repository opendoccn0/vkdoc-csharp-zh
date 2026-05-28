# 重载的 `BeginTransaction()` 方法

由 `IDbConnection` 定义的重载 `BeginTransaction()` 方法提供了对提供程序的`事务对象`的访问。你可以使用 `IDbTransaction` 定义的成员以编程方式与事务会话和底层数据存储进行交互。

```csharp
public interface IDbTransaction : IDisposable
{
  IDbConnection Connection { get; }
  IsolationLevel IsolationLevel { get; }

  void Commit();
  void Rollback();
}
```

## `IDbCommand` 接口的作用

接下来是 `IDbCommand` 接口，它将由数据提供程序的`命令对象`实现。与其他数据访问对象模型一样，命令对象允许以编程方式操作 SQL 语句、存储过程和参数化查询。命令对象还通过重载的 `ExecuteReader()` 方法提供对数据提供程序的数据读取器类型的访问。

```csharp
public interface IDbCommand : IDisposable
{
  IDbConnection Connection { get; set; }
  IDbTransaction Transaction { get; set; }
  string CommandText { get; set; }
  int CommandTimeout { get; set; }
  CommandType CommandType { get; set; }
  IDataParameterCollection Parameters { get; }
  UpdateRowSource UpdatedRowSource { get; set; }

  void Prepare();
  void Cancel();
  IDbDataParameter CreateParameter();
  int ExecuteNonQuery();
  IDataReader ExecuteReader();
  IDataReader ExecuteReader(CommandBehavior behavior);
  object ExecuteScalar();
}
```

## `IDbDataParameter` 和 `IDataParameter` 接口的作用

请注意，`IDbCommand` 的 `Parameters` 属性返回一个实现 `IDataParameterCollection` 的强类型集合。此接口提供对一组符合 `IDbDataParameter` 的类类型（例如参数对象）的访问。

```csharp
public interface IDbDataParameter : IDataParameter
{
  byte Precision { get; set; }
  byte Scale { get; set; }
  int Size { get; set; }
}
```

`IDbDataParameter` 扩展了 `IDataParameter` 接口，以获得以下附加行为：

```csharp
public interface IDataParameter
{
  DbType DbType { get; set; }
  ParameterDirection Direction { get; set; }
  bool IsNullable { get; }
  string ParameterName { get; set; }
  string SourceColumn { get; set; }
  DataRowVersion SourceVersion { get; set; }
  object Value { get; set; }
}
```

正如你将看到的，`IDbDataParameter` 和 `IDataParameter` 接口的功能允许你通过特定的 ADO.NET 参数对象（而不是硬编码的字符串字面量）来表示 SQL 命令（包括存储过程）中的参数。

## `IDbDataAdapter` 和 `IDataAdapter` 接口的作用

你使用`数据适配器`将 `DataSet` 推入和拉出给定的数据存储。`IDbDataAdapter` 接口定义了以下一组属性，你可以使用这些属性来维护相关的选择、插入、更新和删除操作的 SQL 语句：

```csharp
public interface IDbDataAdapter : IDataAdapter
{
  IDbCommand SelectCommand { get; set; }
  IDbCommand InsertCommand { get; set; }
  IDbCommand UpdateCommand { get; set; }
  IDbCommand DeleteCommand { get; set; }
}
```

除了这四个属性之外，ADO.NET 数据适配器还继承了基接口 `IDataAdapter` 中定义的行为。该接口定义了数据适配器类型的关键功能：使用 `Fill()` 和 `Update()` 方法在调用方和底层数据存储之间传输 `DataSet` 的能力。`IDataAdapter` 接口还允许你使用 `TableMappings` 属性将数据库列名映射到更用户友好的显示名称。

```csharp
public interface IDataAdapter
{
  MissingMappingAction MissingMappingAction { get; set; }
  MissingSchemaAction MissingSchemaAction { get; set; }
  ITableMappingCollection TableMappings { get; }

  DataTable[] FillSchema(DataSet dataSet, SchemaType schemaType);
  int Fill(DataSet dataSet);
  IDataParameter[] GetFillParameters();
  int Update(DataSet dataSet);
}
```

## `IDataReader` 和 `IDataRecord` 接口的作用

下一个需要了解的关键接口是 `IDataReader`，它表示给定数据读取器对象支持的常见行为。当你从 ADO.NET 数据提供程序获取与 `IDataReader` 兼容的类型时，你可以以只进、只读的方式遍历结果集。

```csharp
public interface IDataReader : IDisposable, IDataRecord
{
  int Depth { get; }
  bool IsClosed { get; }
  int RecordsAffected { get; }

  void Close();
  DataTable GetSchemaTable();
  bool NextResult();
  bool Read();
}
```

最后，`IDataReader` 扩展了 `IDataRecord`，后者定义了许多成员，允许你从流中提取强类型值，而不是强制转换从数据读取器的重载索引器方法中检索到的通用 `System.Object`。以下是 `IDataRecord` 接口定义：

```
public interface IDataRecord
{
  int FieldCount { get; }
  object this[int i] { get; }
  object this[string name] { get; }
  string GetName(int i);
  string GetDataTypeName(int i);
  Type GetFieldType(int i);
  object GetValue(int i);
  int GetValues(object[] values);
  int GetOrdinal(string name);
  bool GetBoolean(int i);
  byte GetByte(int i);
  long GetBytes(int i, long fieldOffset, byte[] buffer, int bufferoffset, int length);
  char GetChar(int i);
  long GetChars(int i, long fieldoffset, char[] buffer, int bufferoffset, int length);
  Guid GetGuid(int i);
  short GetInt16(int i);
  int GetInt32(int i);
  long GetInt64(int i);
  float GetFloat(int i);
  double GetDouble(int i);
  string GetString(int i);
  Decimal GetDecimal(int i);
  DateTime GetDateTime(int i);
  IDataReader GetData(int i);
  bool IsDBNull(int i);
}
```

**注意：** 你可以使用 `IDataReader.IsDBNull()` 方法在从数据读取器获取值之前以编程方式发现指定字段是否设置为 `null`（以避免触发运行时异常）。还要记住，C# 支持可为空的数据类型（参见第 4 章），这对于与数据库表中可能为 `null` 的数据列进行交互非常理想。