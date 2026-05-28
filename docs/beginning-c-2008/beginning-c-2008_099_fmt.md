# 第 11 章 ■ 探索 .NET 泛型

```csharp
public BaseType Calculate(int row, int col) {
    if (CurrVersion > CalculationVersion[row, col]) {
        CellState[row, col] = Cellsrow, col;
        CalculationVersion[row, col] = CurrVersion;
    }
    return CellState[row, col];
}

public BaseType Calculate(SheetCoordinate coords) {
    return Calculate(coords.Row, coords.Column);
}

public void Calculate() {
    CurrVersion++;
    for (int row = 0; row < Cells.GetLength(0); row++) {
        for (int col = 0; col < Cells.GetLength(1); col++) {
            if (Cells[row, col] != null) {
                Calculate(row, col);
            }
        }
    }
}

public void CalculateRow(int row) {
    CurrVersion++;
    for (int col = 0; col < Cells.GetLength(1); col++) {
        if (Cells[row, col] != null) {
            Calculate(row, col);
        }
    }
}

public void CalculateCol(int col) {
    CurrVersion++;
    if (ColCells[col] == null) {
        return;
    }
    for (int row = 0; row < Cells.GetLength(0); row++) {
        CellState[row, col] = ColCellscol;
    }
}

bool _generateRowCounter;
public bool GenerateRowCounter {
    get {
        return _generateRowCounter;
    }
    set {
        _generateRowCounter = value;
    }
}

public override string ToString() {
    StringBuilder builder = new StringBuilder();
    for (int row = 0; row < Cells.GetLength(0); row++) {
        bool needComma = false;
        if (_generateRowCounter) {
            needComma = true;
            builder.Append(row);
        }
        for (int col = 0; col < Cells.GetLength(1); col++) {
            if (needComma) {
                builder.Append(",");
            }
            else {
                needComma = true;
            }
            if (CellState[row, col] != null) {
                builder.Append(CellState[row, col].ToString());
            }
        }
        builder.Append("\n");
    }
    return builder.ToString();
}
```

`Worksheet<>` 类实现了 `IWorksheet` 接口，但它并未指定工作表应基于哪种类型。由于 `Worksheet<>` 的实现是作为容器类型，因此它无需指定特定类型。

`IWorkbook` 接口的完整实现代码如下所示：

```csharp
class `Workbook` : `TraderBaseClass`, `IWorkbook`, `IEnumerable<string>` {
    `IDictionary<string, IWorksheetBase>` `_worksheets` =
        new `Dictionary<string, IWorksheetBase>()`;
    string `_identifier`;

    public string `Identifier` {
        get {
            return `_identifier`;
        }
    }

    bool `_generateRowCounter`;
    public bool `GenerateRowCounter` {
        get {
            return `_generateRowCounter`;
        }
        set {
            `_generateRowCounter` = value;
        }
    }

    public `Workbook`(string identifier) {
        `_identifier` = identifier;
    }

    public void `Clear`() {
        `_worksheets`.Clear();
    }

    public `IWorksheet<StateType>` `GetSheet<StateType>`(string identifier) {
        lock (`_worksheets`) {
            `IWorksheet<StateType>` retval = null;
            if (`_worksheets`.ContainsKey(identifier)) {
                retval = `_worksheets`[identifier] as `IWorksheet<StateType>`;
            }
            else {
                retval = new `Worksheet<StateType>`(identifier);
                `_worksheets`.Add(identifier, retval);
            }
            return retval;
        }
    }

    public `IWorksheetBase` this[string identifier] {
        get {
            `IWorksheetBase` retval = null;
            lock (`_worksheets`) {
                if (`_worksheets`.ContainsKey(identifier)) {
                    retval = `_worksheets`[identifier];
                }
            }
            return retval;
        }
        set {
            lock (`_worksheets`) {
                if (`_worksheets`.ContainsKey(identifier)) {
                    `_worksheets`.Remove(identifier);
                }
                `_worksheets`.Add(identifier, value);
            }
        }
    }

    `IEnumerator<string>` `IEnumerable<string>.GetEnumerator`() {
        foreach (string identifier in `_worksheets`.Keys) {
            yield return identifier;
        }
    }

    `IEnumerator` `IEnumerable.GetEnumerator`() {
        return (((`IEnumerable<string>`)this) as `IEnumerable`).GetEnumerator();
    }

    public override string `ToString`() {
        string buffer = "";
        foreach (string identifier in this) {
            buffer += "Workbook (" + identifier + ")";
        }
        return buffer;
    }
}
```