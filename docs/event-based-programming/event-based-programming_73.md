# 排版后的内容

要读取响应，`Coordinator`会创建一个`HttpResponse`对象并调用其`Get`方法。

`清单 12-13`和`清单 12-14`展示了`HttpResponse`的 C#和 VB .NET 实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**531**

**清单 12-13.** *HttpResponse 类的 C#实现*

```
public class HttpResponse
{
    Socket socket;
    HttpResponseHeader header;

    public HttpResponseHeader Header
    {
        get {return header;}
    }

    byte[] body;

    public byte[] Body
    {
        get {return body;}
    }

    public int SequenceNumber
    {
        get {return header.SequenceNumber;}
    }

    public HttpResponse(Socket theSocket)
    {
        socket = theSocket;
    }

    public void Get()
    {
        NetworkStream networkStream = new NetworkStream(socket);
        // read the response header
        header = new HttpResponseHeader(networkStream);
        // read the response body (if any)
        if (header.ContentLength == 0)
            return;
        byte[] buffer = new byte[header.ContentLength];
        networkStream.Read(buffer, 0, buffer.Length);
        body = buffer;
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**532**

## 第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**清单 12-14.** *HttpResponse 类的 VB .NET 实现*

```
Public Class HttpResponse
    Private socket As Socket
    Private header As HttpResponseHeader

    Public ReadOnly Property Header() As HttpResponseHeader
        Get
            Return header
        End Get
    End Property

    Private body As Byte()

    Public ReadOnly Property Body() As Byte()
        Get
            Return body
        End Get
    End Property

    Public ReadOnly Property SequenceNumber() As Integer
        Get
            Return header.SequenceNumber
        End Get
    End Property

    Public Sub New(ByVal theSocket As Socket)
        socket = theSocket
    End Sub

    Public Sub [Get]()
        Dim networkStream As New NetworkStream(socket)
        ' read the response header
        header = New HttpResponseHeader(networkStream)
        ' read the response body (if any)
        If header.ContentLength = 0 Then Return
        Dim buffer(header.ContentLength - 1) As Byte
        networkStream.Read(buffer, 0, buffer.Length)
        body = buffer
    End Sub
End Class
```

`Class HttpResponse`使用一个名为`HttpResponseHeader`的辅助类来处理解析接收到的 HTTP 消息中各个字段的细节。`清单 12-15`和`清单 12-16`展示了`HttpResponseHeader`的 C#和 VB .NET 实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**533**

**清单 12-15.** *HttpResponseHeader 类的 C#实现*

```
public class HttpResponseHeader
{
    // key is name, value is value
    Hashtable headers = new Hashtable();
    HttpStatusCode statusCode;

    public int ContentLength
    {
        get
        {
            if (!headers.Contains("Content Length"))
                return 0;
            string s = headers["Content Length"] as string;
            return int.Parse(s);
        }
    }

    public int SequenceNumber
    {
        get
        {
            if (!headers.Contains("Sequence Number"))
                throw new Exception("Sequence Number not found");
            string s = headers["Sequence Number"] as string;
            return int.Parse(s);
        }
    }

    public HttpResponseHeader(NetworkStream theNetworkStream)
    {
        StreamReader reader = GetStreamReader(theNetworkStream);
        Parse(reader);
    }

    StreamReader GetStreamReader(NetworkStream theNetworkStream)
    {
        const byte Cr = 0x0d; // UTF8 CarriageReturn
        // read the incoming data and return it as a StreamReader
        MemoryStream memoryStream = new MemoryStream();
        byte b = (byte) theNetworkStream.ReadByte();
        // the header ends with "\r\n\r\n"
        while (true)
        {
            while (b != Cr)
            {
                memoryStream.WriteByte(b);
                b = (byte) theNetworkStream.ReadByte();
            }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**534**

## 第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

```
            memoryStream.WriteByte(b); // Cr
            b = (byte) theNetworkStream.ReadByte();
            memoryStream.WriteByte(b); // Lf
            b = (byte) theNetworkStream.ReadByte();
            if (b == Cr)
            {
                memoryStream.WriteByte(b); // Cr
                b = (byte) theNetworkStream.ReadByte();
                memoryStream.WriteByte(b); // Lf
                memoryStream.Position = 0;
                StreamReader reader =
                    new StreamReader(memoryStream, Encoding.UTF8);
                return reader;
            }
        }
    }

    public void Parse(StreamReader theReader)
    {
        headers.Clear();
        ParseStatusCode(theReader);
    }
}
```


```csharp
ParseOtherLines(theReader);
}

// 响应必须以如下字符串开头：
// HTTP/1.1 200 OK\r\n

void ParseStatusCode(StreamReader theReader)
{
    string line = theReader.ReadLine();
    if (!line.StartsWith("HTTP"))
        throw new Exception("无效的响应头");
    string[] words = line.Split(' ');
    if (words.Length < 3)
        throw new Exception("无效的响应头");
    int i = int.Parse(words[1]);
    statusCode = (HttpStatusCode) i;
}

void ParseOtherLines(StreamReader theReader)
{
    string line = theReader.ReadLine();
    while (line != null)
    {
        if (line == "") return;
        ParseLine(line);
        line = theReader.ReadLine();
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

