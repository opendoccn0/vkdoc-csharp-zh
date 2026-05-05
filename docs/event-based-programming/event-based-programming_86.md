# 637

## VB .NET 代码

```
' class PricedItem
<Serializable()>
Public Class PricedItem

    Private name As String
    Public Property Name() As String
        Get
            Return name
        End Get
        Set(ByVal Value As String)
            name = Value
        End Set
    End Property

    Private cost As Decimal
    Public Property Cost() As Decimal
        Get
            Return cost
        End Get
        Set(ByVal Value As Decimal)
            cost = Value
        End Set
    End Property

    Public Overrides Function ToString() As String
        Return name
    End Function

    ' public default constructor is required in serializable classes
    Public Sub New()
    End Sub

    Public Sub New(ByVal theName As String, ByVal theCost As Decimal)
        name = theName
        cost = theCost
    End Sub
End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

