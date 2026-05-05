# 第 12 章 ■ 案例研究 2：管道化 HTTP 服务

**清单 12-20.** *Send 方法在等待响应时阻塞的位置*

C#

```csharp
public string Send(string theLocalPath, int theSequenceNumber, string theMessage)
{
    ThreadSemaphore semaphore = null;
    lock(this)
    {
        // …
        semaphore = blockedRequests.Add(theSequenceNumber, theMessage);
    }

    // 阻塞直到响应到达或发生超时
    if (!semaphore.Wait(rxTimeout))
        throw new Exception("No response received");

    // 从信号量中获取响应
    byte[] response = semaphore.response;
    blockedRequests.Remove(theSequenceNumber);
    return Encoding.UTF8.GetString(response);
}
```

VB .NET

```vbnet
Public Function Send(ByVal theLocalPath As String,
                     ByVal theSequenceNumber As Integer,
                     ByVal theMessage As String) As String
    Dim semaphore As ThreadSemaphore = Nothing
    SyncLock (Me)
        ' …
        semaphore = blockedRequests.Add(theSequenceNumber, theMessage)
    End SyncLock

    ' 阻塞直到响应到达或发生超时
    If Not semaphore.Wait(_rxTimeout) Then
        Throw New Exception("No response received")
    End If

    ' 从信号量中获取响应
    Dim response As Byte() = semaphore.response
    blockedRequests.Remove(theSequenceNumber)
    Return Encoding.UTF8.GetString(response)
End Function
```


从客户端的角度来看，对 `CoordinatorRequestHandler.Send` 的调用会一直阻塞，直到收到响应或发生超时。调用者并不知道其他请求可能正在通过同一条连接发往同一台主机。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 15](img/index-546_1.png)

