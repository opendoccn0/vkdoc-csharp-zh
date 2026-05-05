# 第 12 章 ■ 案例研究 2：管道化 HTTP 服务

**541**

**清单 12-19.** *使用 BlockedRequests 类将响应与请求匹配*

C#

```csharp
void HandleResponse(Socket theSocket)
{
    // 读取响应
    HttpResponse response = new HttpResponse(theSocket);
    response.Get();

    // 获取阻塞请求线程的信号量
    ThreadSemaphore semaphore = blockedRequests.Get(response.SequenceNumber);
    if (semaphore == null)
        throw new Exception("No pending request found for response");

    // 将响应保存到信号量中
    semaphore.response = response.Body;

    // 解除等待此响应的请求线程的阻塞
    semaphore.Signal();
}
```

VB .NET

```vbnet
Sub HandleResponse(ByVal theSocket As Socket)
    ' 读取响应
    Dim response As New HttpResponse(theSocket)
    response.Get()

    ' 获取阻塞请求线程的信号量
    Dim semaphore As ThreadSemaphore = blockedRequests.Get(response.SequenceNumber)
    If semaphore Is Nothing Then
        Throw New Exception("No pending request found for response")
    End If

    ' 将响应保存到信号量中
    semaphore.response = response.Body

    ' 解除等待此响应的请求线程的阻塞
    semaphore.Signal()
End Sub
```

请求线程在清单 12-20 中以粗体显示的 `Send` 方法中被阻塞。当线程恢复时（假设未发生超时），响应作为 `ThreadSemaphore` 对象中的一个字段可用。代码从 `ThreadSemaphore` 中检索响应，并将其作为 `Send` 方法的结果返回。当方法返回时，代码在调用者原先所在的线程上运行。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**542**

