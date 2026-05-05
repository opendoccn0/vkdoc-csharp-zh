# 638

```
' class WorkOrder
<Serializable()>
Public Class WorkOrder
    Private model As String
    Public Property Model() As String
        Get
            Return model
        End Get
        Set(ByVal Value As String)
            model = Value
        End Set
    End Property

    Private style As String
    Public Property Style() As String
        Get
            Return style
        End Get
        Set(ByVal Value As String)
            style = Value
        End Set
    End Property

    Private color As String
    Public Property Color() As String
        Get
            Return color
        End Get
        Set(ByVal Value As String)
            color = Value
        End Set
    End Property

    Private options As PricedItem()
    Public Property Options() As PricedItem()
        Get
            Return options
        End Get
        Set(ByVal Value As PricedItem())
            options = Value
        End Set
    End Property

    Private id As String
    Public Property Id() As String
        Get
            Return id
        End Get
        Set(ByVal Value As String)
            id = Value
        End Set
    End Property

    ' public default constructor is required in serializable classes
    Public Sub New()
    End Sub

    Public Sub New(ByVal theModel As String,
        ByVal theStyle As String,
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

