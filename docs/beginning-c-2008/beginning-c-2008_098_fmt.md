# .NET 泛型与工作表管理

乍看之下，.NET 泛型似乎让一切变得更加复杂。然而，实际情况并非表面所见。.NET 泛型实际上要求我们更加明确。我们希望能够定义特定的工作表类型，这意味着工作簿必须管理一个包含多种类型的混合列表。如第 9 章所述，非 .NET 泛型列表类型无法控制列表中是否包含混合类型。

要解决工作表问题，我们需要戴上面向对象思维的帽子。

## 定义基础工作表接口

首先，什么是工作表？它是一个电子表格，扮演着二维对象的角色，并且适用于所有类型的工作表。因此，第一个接口是基础工作表，定义如下：

```csharp
using Devspace.Trader.Common;

public interface IWorksheetBase : IDebug {
    void Dimension(int rows, int cols);
    int MaxRows { get; }
    int MaxCols { get; }
}
```

`IWorksheetBase` 的接口定义包含一个方法和两个属性。方法 `Dimension()` 用于设置单个电子表格允许的最大行数和列数。属性 `MaxRows` 和 `MaxCols` 分别返回最大行数和列数。

这些属性和方法与工作表管理的具体类型无关，但该接口能够唯一地将实例标识为一种电子表格类型。

在工作簿代码中，工作表列表将按如下方式定义：`List<IWorksheetBase> _worksheets;`

现在，工作簿知道自己包含一系列工作表，但工作簿并不关心这些工作表的类型。当工作簿的用户想要操作某个工作表时，他们可以从工作簿中检索该工作表，但用户需要知道该工作表的类型。

## 定义 SheetCoordinate 类型

电子表格（工作表）的单元格通过行和列来标识，但为了简化声明，我们可以定义一个名为 `SheetCoordinate` 的类型，该类型同时包含行和列。以下是 `SheetCoordinate` 的定义方式：

```csharp
public struct SheetCoordinate {
    public int Row;
    public int Column;

    public SheetCoordinate(int row, int column) {
        if (row < 0) {
            throw new ArgumentOutOfRangeException("Row is below zero");
        }
        if (column < 0) {
            throw new ArgumentOutOfRangeException("Column is below zero");
        }
        Row = row;
        Column = column;
    }

    public SheetCoordinate OneUp {
        get {
            return new SheetCoordinate(Row - 1, Column);
        }
    }

    public SheetCoordinate OneDown {
        get {
            return new SheetCoordinate(Row + 1, Column);
        }
    }

    public SheetCoordinate OneLeft {
        get {
            return new SheetCoordinate(Row, Column - 1);
        }
    }

    public SheetCoordinate OneRight {
        get {
            return new SheetCoordinate(Row, Column + 1);
        }
    }
}
```

在 `SheetCoordinate` 的声明中，请注意使用的是 `struct` 而非 `class`。我们本可以使用类，但 `SheetCoordinate` 可以被视为一段数据。`SheetCoordinate` 是一种用于存储其他类型所需信息的类型。数据类型可能会进行一些处理，但目的只是为了更方便地操作数据。例如，请注意 `SheetCoordinate` 如何提供方法来生成新的 `SheetCoordinate` 实例，这些实例可能向上移动一行或向右移动一列。

## 使用泛型扩展工作表定义

下一步是扩展工作表定义，并使用 .NET 泛型来定义工作表的类型。以下是 `IWorksheet` 的完整定义：

```csharp
public interface IWorksheet<BaseType> : IWorksheetBase {
    void AssignColCalculation(int col,
        Func<IWorksheet<BaseType>, int, int, BaseType> cb);
    void AssignCellCalculation(int row, int col,
        Func<IWorksheet<BaseType>, int, int, BaseType> cb);
    BaseType GetCellState(int row, int col);
    void SetCellState(int row, int col, BaseType val);
    void AssignCellCalculation(SheetCoordinate coords,
        Func<IWorksheet<BaseType>, int, int, BaseType> cb);
    BaseType GetCellState(SheetCoordinate coords);
    void SetCellState(SheetCoordinate coords, BaseType val);
    void Calculate();
    void CalculateCol(int col);
    void CalculateRow(int row);
    BaseType Calculate(int row, int col);
    BaseType Calculate(SheetCoordinate coords);
    BaseType [,] Data { get; }
}
```

`IWorksheet`的声明是一个.NET 泛型类型，其中`BaseType`是一个.NET 泛型参数，代表电子表格的类型。由于`IWorksheet`是一种电子表格类型，它继承自`IWorksheetBase`接口，这使得`IWorksheet`可以成为`IWorksheet`实例混合集合的一部分。`IWorksheet`接口相当复杂，包含许多方法。然而，这里我们关注的是接口的概念，而不是具体的方法。

如果你查看代码中加粗的行，你会注意到接口如何对操作进行具体定义，但对操作中使用的类型却保持模糊。这正是你在使用.NET 泛型时想要实现的效果。你希望采用高层次的方法，指明哪些操作可用，但省略操作中操作的具体类型。这些类型将由另一位程序员稍后指定。

`注意` 当你使用.NET 泛型类型（如`IWorksheet`）来继承非.NET 泛型类型（如`IWorksheetBase`）时，你可以轻松地使用.NET 泛型类型声明来标识你试图通过某种特化来描述的一般类型。从面向对象的角度来看，非.NET 泛型基类型（`IWorksheetBase`）充当了一个占位符，用于指示集合的类型满足特定条件。

## 定义`IWorkbook`接口

现在我们已经完成了`IWorksheet<>`和`IWorksheetBase`接口，可以定义工作簿接口了。工作簿接口不会是一个.NET 泛型类型，因为一个工作簿将包含多种工作表类型。然而，正如你将看到的，我们可以优化这个接口，使其更易于使用工作簿。

目前，让我们考虑一个没有.NET 泛型类型的普通`IWorkbook`接口：

```csharp
using Devspace.Trader.Common;

public interface IWorkbook : IDebug {
    IWorksheetBase this[string identifier] { get; set; }
    string Identifier { get; }
}
```

`IWorkbook`接口定义了一个属性`Identifier`和一个索引器`this`。任何实现`IWorkbook`的类都应包含对`IWorksheet<>`实例的多个引用。管理这些引用是`IWorkbook`接口实现的责任，而不是`IWorkbook`接口本身的责任。

**注意** `IWorkbook`接口没有提供`Clear()`方法来重置工作簿并删除所有引用的工作表。提供一个`Clear()`方法似乎是合乎逻辑的，但在垃圾回收环境中，这并非必要。如果你不再想使用某个工作簿，只需不再引用它——垃圾回收器会处理其余的事情。这种方法类似于在派对上为客人提供瓷盘或纸盘的选择。瓷盘可能看起来更好，但它们易碎且需要清洗。纸盘则是一次性使用后丢弃。当然，纸盘存在回收问题，而在.NET中则没有，因为内存会为你回收。

## 标识符与索引器

属性`Identifier`用于标识实例所引用的工作簿。该标识符可能是一个路径或文件名，完全取决于`IWorkbook`的实现。

索引器是查找和检索工作表的主要方式，每个工作表通过字符串标识符引用。实际上，标识符不必是字符串——它可以是自定义类型、枚举或实现的接口。使用字符串可以保持简单，但存在维护问题。

假设所有工作簿都有一个配置工作表。因此，在大部分代码中，我们使用`"configuration"`字符串标识符。然而，一个新程序员决定使用`"Configuration"`（首字母大写）。这个微小的变化会导致问题，因为`"configuration"`本应是小写字母c开头。示例如下：

```csharp
IWorkbook workbook;
IWorksheetBase worksheet1 = workbook["configuration"];
IWorksheetBase worksheet2 = workbook["Configuration"];
```

加粗的代码表示手动输入的缓冲区，被视为硬编码。更好的替代方案是硬编码一个结构体，然后在源代码中引用它，如下所示：

```csharp
public static class WorksheetIdentifiers {
    public const string Configuration = "configuration";
}

IWorkbook workbook;
IWorksheetBase worksheet1 = workbook[WorksheetIdentifiers.Configuration];
IWorksheetBase worksheet2 = workbook[WorksheetIdentifiers.Configuration];
```

`WorksheetIdentifiers`类仍然包含一个硬编码的字符串缓冲区，但它已被集中到单一位置。工作簿索引器引用`WorksheetIdentifiers`类中的标识符。因此，如果你更改了`WorksheetIdentifiers`类，你也会更改索引器使用的标识符。这样，你就减少了因拼写错误导致应用程序崩溃的可能性。

## 泛型索引器的挑战

让我们回到`IWorkbook`接口。索引器的类型是`IWorksheetBase`，这虽然正确，但有点繁琐，因为`IWorksheetBase`接口是一个基础接口，很可能不是你实际使用的接口。你实际想要使用的接口是`IWorksheet<>`，问题就在这里。要获取`IWorksheet`实例，你需要进行类型转换。

```csharp
IWorkbook workbook;
IWorksheet<string> worksheet = workbook[WorksheetIdentifiers.Configuration] as IWorksheet<string>;
```

加粗的代码是每次你想引用`IWorksheet`实例时都需要进行的类型转换。类型转换不是什么大问题，但很繁琐。我更希望能够调用一个返回我所需类型的属性、方法或索引器。

这是一个问题，因为我使用索引器、属性或方法的方式是作为混合类型，而索引器不能定义为混合类型——只能定义固定类型的索引器。要理解这个问题，请看以下可编译的工作簿声明：

```csharp
...
using Devspace.Trader.Common;

public interface IWorkbook<BaseType> : IDebug {
    IWorksheet<BaseType> this[string identifier] { get; set; }
    string Identifier { get; }
}
```

在这个`IWorkbook`声明中，我们使用了.NET泛型类型，但问题在于索引器只能返回单一类型的`IWorksheet`实例，例如`double`或`string`。请记住，我们有多种工作表类型（如图11-2所示）。

我们想要做的是使用方法级别的.NET泛型声明，如下所示：

```csharp
public interface IMixedType {
    Func<Datatype> this<Datatype>[string identifier] { get; set; }
}
```

方法级别声明的问题在于它无法编译。声明.NET泛型参数有两种方式。第一种是在类型级别声明。

```csharp
class MyType<GenericType> { }
```

在类型级别声明意味着，每当你使用该类型并为.NET泛型参数指定一个类型时，`MyType`就固定为某个特定类型。因此，假设我们这样声明`MyType`：

```csharp
MyType<int> cls = new MyType<int>();
```

现在`MyType`的类型是`MyType`和`int`，并且`MyType`中对`GenericType`的任何引用都将变为`int`。这种形式的.NET泛型解决了许多问题，如第9章所述。

但在`IWorkbook`的情况下，我们不希望固定类型。我们希望集合类型能够包含`IWorksheet`的混合类型。实现这一目标的方法是使用.NET泛型方法，如下所示：

```csharp
class MyType { GenericType Method<GenericType>() { ... } }
```

现在，.NET泛型参数与方法关联，而非类型。这意味着 `MyType` 可以混合类型。因此，我们可以拥有不同的 `IWorksheet` 类型。如果存在一个支持混合类型的索引器，那岂不是很好？遗憾的是，你只能在类型级别声明 .NET 泛型索引器和属性。因此，将 .NET 泛型参数用于索引器或属性是行不通的。在我看来，这确实是 C# 语言设计上的一个缺陷，因为它意味着我们需要编写如下代码：

```csharp
using Devspace.Trader.Common;

public interface IWorkbook : IDebug {
    IWorksheet<BaseType> GetSheet<BaseType>(string identifier);
    IWorksheetBase this[string identifier] { get; set; }
    string Identifier { get; }
}
```

在这个修改后的声明中，`GetSheet()` 方法扮演了索引器 get 部分的角色，但请注意我们声明 .NET 泛型 `BaseType` 参数的位置。该声明出现在方法标识符之后、第一个括号之前。在 `IWorkbook` 的情况下，我们使用方法级别的 .NET 泛型参数，让调用者能够决定工作表实例的类型。`IWorkbook` 的实现除了执行适当的类型转换外，无需做其他任何事情。当处理混合类型时（如 `IWorkbook` 的情况），方法级别的 .NET 泛型参数非常有用。

之前需要类型转换才能检索工作表的代码，现在重写如下：

```csharp
IWorkbook workbook;
IWorksheet<string> worksheet =
    workbook.GetSheet<string>(WorksheetIdentifiers.Configuration);
```

类型转换并未完全消失。它是在 `GetSheet<>()` 方法的实现中为我们完成的，如下代码所示：

```csharp
public IWorksheet<MethodBaseType>
    GetSheet<MethodBaseType>(string identifier) {
    lock (_worksheets) {
        IWorksheet<MethodBaseType> retval = null;
        if (_worksheets.ContainsKey(identifier)) {
            retval =
                _worksheets[identifier] as IWorksheet<MethodBaseType>;
        }
        else {
            retval = new Worksheet<MethodBaseType>(identifier);
            _worksheets.Add(identifier, retval);
        }
        return retval;
    }
}
```

加粗的代码显示我们仍然有类型转换，但该类型转换位于方法内部，并且使用了在方法级别声明的`.NET` 泛型参数。

## 实现服务器端电子表格

现在，让我们看看如何实现工作簿和工作表。以下是 `IWorksheet` 接口实现的完整代码：

```csharp
class Worksheet<BaseType> : TraderBaseClass, IWorksheet<BaseType>, IWorksheetSerialize {
    BaseType[,] CellState;
    Func<IWorksheet<BaseType>, int, int, BaseType>[,] Cells;
    Func<IWorksheet<BaseType>, int, int, BaseType>[] ColCells;
    int[,] CalculationVersion;
    int CurrVersion;
    int _maxRows;
    int _maxCols;
    string _identifier;

    public Worksheet() {
    }

    public Worksheet(string identifier) {
        _identifier = identifier;
    }

    public void Dimension(int rows, int cols) {
        CellState = new BaseType[rows, cols];
        Cells = new Func<IWorksheet<BaseType>, int, int, BaseType>[rows, cols];
        CalculationVersion = new int[rows, cols];
        ColCells = new Func<IWorksheet<BaseType>, int, int, BaseType>[cols];
        CurrVersion = 0;
        _maxRows = rows;
        _maxCols = cols;
    }

    public int MaxRows {
        get {
            return _maxRows;
        }
    }

    public int MaxCols {
        get {
            return _maxCols;
        }
    }

    public BaseType[,] Data {
        get {
            return CellState;
        }
    }

    public void AssignCellState(int row, int col, object value) {
        CellState[row, col] = (BaseType)value;
    }

    public void AssignCellCalculation(int row, int col,
        Func<IWorksheet<BaseType>, int, int,
        BaseType> cb) {
        Cells[row, col] = cb;
    }

    public BaseType GetCellState(int row, int col) {
        return CellState[row, col];
    }

    public void SetCellState(int row, int col, BaseType val) {
        CellState[row, col] = val;
        Cells[row, col] = null;
    }

    public void AssignCellCalculation(SheetCoordinate coords,
        Func<IWorksheet<BaseType>, int, int,
        BaseType> cb) {
    }
}
```

```csharp
AssignCellCalculation(coords.Row, coords.Column, cb);
}

public void AssignColCalculation(int col, Func<IWorksheet<BaseType>, int, int, BaseType> cb) {
    ColCells[col] = cb;
}

public BaseType GetCellState(SheetCoordinate coords) {
    return GetCellState(coords.Row, coords.Column);
}

public void SetCellState(SheetCoordinate coords, BaseType val) {
    SetCellState(coords.Row, coords.Column, val);
}
```