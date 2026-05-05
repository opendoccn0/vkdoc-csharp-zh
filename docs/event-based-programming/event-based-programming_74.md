# 第 12 章 ■ 案例研究 2：流水线 HTTP 服务

**535**

```csharp
void ParseLine(string theLine)
{
    string[] words = theLine.Split(':');
    if (words.Length == 0)
        throw new Exception("无效的响应头");
    headers.Add(words[0], words[1]);
}
}
```

**清单 12-16.** *HttpResponseHeader 类的 VB .NET 实现*

```vbnet
Public Class HttpResponseHeader
    ' key 是名称，value 是值
    Private headers As New Hashtable
    Private statusCode As HttpStatusCode

    Public ReadOnly Property ContentLength() As Integer
        Get
            If Not headers.Contains("Content Length") Then Return 0
            Dim s As String = DirectCast( headers("Content Length"), String)
            Return Integer.Parse(s)
        End Get
    End Property

    Public ReadOnly Property SequenceNumber() As Integer
        Get
            If Not headers.Contains("Sequence Number") Then
                Throw New Exception("未找到序列号")
            End If
            Dim s As String = DirectCast( headers("Sequence Number"), String)
            Return Integer.Parse(s)
        End Get
    End Property

    Public Sub New(ByVal theNetworkStream As NetworkStream)
        Dim reader As StreamReader = GetStreamReader(theNetworkStream)
        Parse(reader)
    End Sub

    Function GetStreamReader(ByVal theNetworkStream as NetworkStream) as StreamReader
        Const Cr As Byte = &HD ' UTF8 回车符
        ' 读取传入数据并将其作为 StreamReader 返回
        Dim memoryStream As New MemoryStream
        Dim b As Byte = CByte(theNetworkStream.ReadByte())
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**536**

