# 第 12 章 ■ 案例研究 2：流水线 HTTP 服务

**537**

```vbnet
    Sub ParseLine(ByVal theLine As String)
        Dim words As String() = theLine.Split(":"c)
        If words.Length = 0 Then
            Throw New Exception("无效的响应头")
        End If
        headers.Add(words(0), words(1))
    End Sub
End Class
```

当请求等待响应时，它们的线程会被阻塞。`HttpService` 使用两个名为 `ThreadSemaphore` 和 `RequestQueue` 的类来管理被阻塞的线程。清单 12-17 和清单 12-18


展示 C# 和 VB .NET 中这两个类的实现。

**列表 12-17.** *C# 实现 `ThreadSemaphore` 和 `RequestQueue`*

```csharp
public class ThreadSemaphore
{
    public ManualResetEvent requestEvent = new ManualResetEvent(false);
    public int sequenceNumber;
    public string request;
    public byte[] response;
    public bool inUse;
    public DateTime startTime;

    public bool Wait(TimeSpan theDuration)
    {
        return requestEvent.WaitOne(theDuration, true);
    }

    public void Signal()
    {
        requestEvent.Set();
    }
}

public class RequestQueue
{
    static RequestQueue singleton;

    public static RequestQueue Singleton
    {
        get
        {
            if (singleton == null)
                singleton = new RequestQueue();
            return singleton;
        }
    }

    // a pool of prebuilt semaphores used with blocked requests
    ThreadSemaphore[] semaphores;

    // key is SequenceNumber, value is RequestSemaphore
    Hashtable blockedRequests = new Hashtable();

    public RequestQueue()
    {
        // we support up to 500 concurrent requests.
        // The value is arbitrary
        semaphores = new ThreadSemaphore[500];
        for (int i = 0; i < semaphores.Length; i++)
        {
            ThreadSemaphore semaphore = new ThreadSemaphore();
            semaphore.requestEvent = new ManualResetEvent(false);
            semaphores[i] = semaphore;
        }
    }

    public ThreadSemaphore Add(int theSequenceNumber, string theRequest)
    {
        lock(this)
        {
            ThreadSemaphore semaphore = GetFirstAvailableSemaphore();
            blockedRequests.Add(theSequenceNumber, semaphore);
            semaphore.requestEvent.Reset();
            semaphore.sequenceNumber = theSequenceNumber;
            semaphore.request = theRequest;
            semaphore.response = null;
            semaphore.startTime = DateTime.Now;
            return semaphore;
        }
    }

    ThreadSemaphore GetFirstAvailableSemaphore()
    {
        lock(this)
        {
            foreach (ThreadSemaphore semaphore in semaphores)
            {
                if (semaphore.inUse) continue;
                semaphore.inUse = true;
                return semaphore;
            }
        }
        throw new Exception("RequestQueue: No semaphores available");
    }

    public void Remove(int theSequenceNumber)
    {
        lock(this)
        {
            ThreadSemaphore semaphore =
                blockedRequests[theSequenceNumber] as ThreadSemaphore;
            blockedRequests.Remove(theSequenceNumber);
            semaphore.inUse = false;
        }
    }

    public ThreadSemaphore Get(int theSequenceNumber)
    {
        return blockedRequests[theSequenceNumber] as ThreadSemaphore;
    }
}
```

**列表 12-18.** *VB .NET 实现 `ThreadSemaphore` 和 `RequestQueue`*

```vbnet
Public Class ThreadSemaphore
    Public requestEvent As New ManualResetEvent(False)
    Public sequenceNumber As Integer
    Public request As String
    Public response As Byte()
    Public inUse As Boolean
    Public startTime As DateTime

    Public Function Wait(ByVal theDuration As TimeSpan) As Boolean
        Return requestEvent.WaitOne(theDuration, True)
    End Function

    Public Sub Signal()
        requestEvent.Set()
    End Sub
End Class

Public Class RequestQueue
    Private Shared singleton As RequestQueue

    Public Shared ReadOnly Property Singleton() As RequestQueue
        Get
            If singleton Is Nothing Then
                singleton = New RequestQueue
            End If
            Return singleton
        End Get
    End Property

    ' a pool of prebuilt semaphores used with blocked requests.
    ' We support up to 500 concurrent requests. The value is arbitrary
    Private semaphores(500) As ThreadSemaphore

    ' key is SequenceNumber, value is RequestSemaphore
    Private blockedRequests As New Hashtable

    Public Sub New()
        For i As Integer = 0 To semaphores.Length - 1
            Dim semaphore As New ThreadSemaphore
            semaphore.requestEvent = New ManualResetEvent(False)
            semaphores(i) = semaphore
        Next
    End Sub

    Public Function Add(ByVal theSequenceNumber As Integer,
                        ByVal theRequest As String) As ThreadSemaphore
        SyncLock (Me)
            Dim semaphore As ThreadSemaphore = GetFirstAvailableSemaphore()
            blockedRequests.Add(theSequenceNumber, semaphore)
            semaphore.requestEvent.Reset()
            semaphore.sequenceNumber = theSequenceNumber
            semaphore.request = theRequest
            semaphore.response = Nothing
            semaphore.startTime = DateTime.Now
            Return semaphore
        End SyncLock
    End Function

    Private Function GetFirstAvailableSemaphore() As ThreadSemaphore
        SyncLock (Me)
            For Each semaphore As ThreadSemaphore In semaphores
                If semaphore.inUse Then Continue For
                semaphore.inUse = True
                Return semaphore
            Next
        End SyncLock
        Throw New Exception("RequestQueue: No semaphores available")
    End Function

    Public Sub Remove(ByVal theSequenceNumber As Integer)
        SyncLock (Me)
            Dim semaphore As ThreadSemaphore =
                CType(blockedRequests(theSequenceNumber), ThreadSemaphore)
            blockedRequests.Remove(theSequenceNumber)
            semaphore.inUse = False
        End SyncLock
    End Sub

    Public Function Get(ByVal theSequenceNumber As Integer) As ThreadSemaphore
        Return CType(blockedRequests(theSequenceNumber), ThreadSemaphore)
    End Function
End Class
```


```vbnet
Return semaphore

End SyncLock

End Function

Function GetFirstAvailableSemaphore() As ThreadSemaphore
    SyncLock (Me)
        For Each semaphore As ThreadSemaphore In semaphores
            If Not semaphore.inUse Then
                semaphore.inUse = True
                Return semaphore
            End If
        Next
    End SyncLock
    Throw New Exception("RequestQueue: No semaphores available")
End Function

Public Sub Remove(ByVal theSequenceNumber As Integer)
    SyncLock (Me)
        Dim semaphore As ThreadSemaphore = DirectCast(blockedRequests(theSequenceNumber), ThreadSemaphore)
        blockedRequests.Remove(theSequenceNumber)
        semaphore.inUse = False
    End SyncLock
End Sub

Public Function Get As ThreadSemaphore
    Return DirectCast(blockedRequests(theSequenceNumber), ThreadSemaphore)
End Function

End Class
```

当检测到响应时，类 `Receiver` 会向 `CoordinatorConnection` 触发一个 `Receive` 事件，随后该事件使用代码获取休眠的请求线程，将响应传递给它，并唤醒该线程。清单 12-19 中以粗体显示了请求线程的信号量被发出信号的行。

[www.it-ebooks.info](http://www.it-ebooks.info/)

