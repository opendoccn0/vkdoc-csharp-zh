# 636

## 第 13 章 ■ 案例研究 3：分布式工作流系统

## C# 代码

```csharp
// class PricedItem
[Serializable]
public class PricedItem
{
    string name;
    public string Name
    {
        get {return name;}
        set {name = value;}
    }

    decimal cost;
    public decimal Cost
    {
        get {return cost;}
        set {cost = value;}
    }

    public override string ToString()
    {
        return name;
    }

    // public default constructor is required in serializable classes
    public PricedItem()
    {
    }

    public PricedItem(string theName, decimal theCost)
    {
        name = theName;
        cost = theCost;
    }
}
```

```csharp
// class WorkOrder
[Serializable]
public class WorkOrder
{
    string model;
    public string Model
    {
        get {return model;}
        set {model = value;}
    }

    string style;
    public string Style
    {
        get {return style;}
        set {style = value;}
    }

    string color;
    public string Color
    {
        get {return color;}
        set {color = value;}
    }

    PricedItem[] options;
    public PricedItem[] Options
    {
        get {return options;}
        set {options = value;}
    }

    string id;
    public string Id
    {
        get {return id;}
        set {id = value;}
    }

    // public default constructor is required in serializable classes
    public WorkOrder()
    {
    }

    public WorkOrder(string theModel, string theStyle,
        Color theColor, PricedItem[ ] theOptions)
    {
        model = theModel;
        style = theStyle;
        color = theColor.Name;
        options = theOptions;
        id = Guid.NewGuid().ToString();
    }
}
```

[`www.it-ebooks.info`](http://www.it-ebooks.info/)