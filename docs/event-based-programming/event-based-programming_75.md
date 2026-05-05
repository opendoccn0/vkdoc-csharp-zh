# 第 12 章 ■ 案例研究 2：流水线 HTTP 服务

```vbnet
        ' 头部以 "\r\n\r\n" 结尾
        While True
            While (b <> Cr)
                memoryStream.WriteByte(b)
                b = CByte(theNetworkStream.ReadByte())
            End While
            memoryStream.WriteByte(b) ' Cr
            b = CByte(theNetworkStream.ReadByte())
            memoryStream.WriteByte(b) ' Lf
            b = CByte(theNetworkStream.ReadByte())
            If (b = Cr) Then
                memoryStream.WriteByte(b) ' Cr
                b = CByte(theNetworkStream.ReadByte())
                memoryStream.WriteByte(b) ' Lf
                memoryStream.Position = 0
                Dim reader As New StreamReader(memoryStream, Encoding.UTF8)
                Return reader
            End If
        End While
    End Function

    Public Sub Parse(ByVal theReader As StreamReader)
        headers.Clear()
        ParseStatusCode(theReader)
        ParseOtherLines(theReader)
    End Sub

    ' 响应必须以如下字符串开头：
    ' HTTP/1.1 200 OK\r\n
    Sub ParseStatusCode(ByVal theReader As StreamReader)
        Dim line As String = theReader.ReadLine()
        If Not line.StartsWith("HTTP") Then
            Throw New Exception("无效的响应头")
        End If
        Dim words As String() = line.Split(" "c)
        If words.Length < 3 Then
            Throw New Exception("无效的响应头")
        End If
        Dim i As Integer = Integer.Parse(words(1))
        statusCode = CType(i, HttpStatusCode)
    End Sub

    Sub ParseOtherLines(ByVal theReader As StreamReader)
        Dim line As String = theReader.ReadLine()
        While Not line Is Nothing
            If line = String.Empty Then Return
            ParseLine(line)
            line = theReader.ReadLine()
        End While
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

