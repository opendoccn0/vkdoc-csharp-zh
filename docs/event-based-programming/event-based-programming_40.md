# 第 8 章：事件触发的机制

当`Sender`需要向`Recipient`发送消息时，它会触发一个`SendMessage`事件。接收方的名称由`Initializer`设置，因此`Sender`在编译时并不知道哪个对象会接收其消息。在启动时，`Initializer`将`Sender`的`SendMessage`事件绑定到`Messaging`对象。`Messaging`对象管理一个内部缓存，其中存储了名称与地址的对应关系。为了确定给定名称的地址，它会访问一个目录服务。接收方名称可能类似于`AccountingSystem`；地址可能类似于`accounting.mycompany.com`或`192.168.10.2`。

一旦地址确定，`Messaging`对象就会将消息发送给接收方。清单 8-3 和清单 8-4 分别用 C#和 VB .NET 展示了一个简单示例。

**清单 8-3.** *通过消息传递对象发送消息（C#）*

```csharp
public class Initializer
{
    public void InitializeSender(Sender theSender, Messaging theMessagingObject)
    {
        theSender.Recipient = "Accounting";
        theSender.OnSendMessage += new
            Sender.SendMessageHandler(theMessagingObject.SendMessage);
    }
}

public class Sender
{
    string recipient;

    public string Recipient
    {
        get {return recipient;}
        set {recipient = value;}
    }

    public void SendMessage()
    {
        // 触发 OnSendMessage 事件
        FireSendMessage(Recipient, "Hello");
    }

    public delegate void SendMessageHandler(string theName, string theMessage);
    public event SendMessageHandler OnSendMessage;

    public void FireSendMessage(string theName, string theMessage)
    {
        if (OnSendMessage == null) return;
        OnSendMessage(theName, theMessage);
    }
}

public class Messaging
{
    Hashtable recipients = new Hashtable(); // 键是名称，值是地址

    public string LookupAddress(string theRecipientName)
    {
        if (recipients.ContainsKey(theRecipientName))
            return recipients[theRecipientName] as string;
        else
        {
            // 在目录服务中查找接收方地址
            string address = DirectoryService.Lookup(theRecipientName);
            recipients.Add(theRecipientName, address);
            return address;
        }
    }

    public void SendMessage(string theRecipientName, string theMessage)
    {
        // 获取接收方地址
        string address = LookupAddress(theRecipientName);
        // 发送消息 ...
    }
}
```

**清单 8-4.** *通过消息传递对象发送消息（VB .NET）*

```vbnet
Public Class Initializer
    Public Sub InitializeSender(ByVal theSender As Sender,
                                ByVal theMessagingObject As Messaging)
        theSender.Recipient = "Accounting"
        AddHandler theSender.OnSendMessage, AddressOf theMessagingObject.SendMessage
    End Sub
End Class

Public Class Sender
    Private recipient As String

    Public Property Recipient() As String
        Get
            Return recipient
        End Get
        Set(ByVal Value As String)
            recipient = Value
        End Set
    End Property

    Public Sub SendMessage()
        ' 触发 OnSendMessage 事件
        FireSendMessage(Recipient, "Hello")
    End Sub

    Public Event OnSendMessage(ByVal theName As String, ByVal theMessage As String)
    Public Sub FireSendMessage(ByVal theName As String, ByVal theMessage As String)
        RaiseEvent OnSendMessage(theName, theMessage)
    End Sub
End Class

Public Class Messaging
    Private recipients As New Hashtable ' 键是名称，值是地址

    Public Function LookupAddress(ByVal theRecipientName As String) As String
        If (recipients.ContainsKey(theRecipientName)) Then
            Return CStr(recipients(theRecipientName))
        Else
            ' 在目录服务中查找接收方地址
            Dim address As String = DirectoryService.Lookup(theRecipientName)
            recipients.Add(theRecipientName, address)
            Return address
        End If
    End Function

    Public Sub SendMessage(ByVal theRecipientName As String,
                           ByVal theMessage As String)
        ' 获取接收方地址
        Dim address As String = LookupAddress(theRecipientName)
        ' 发送消息 ...
    End Sub
End Class
```



