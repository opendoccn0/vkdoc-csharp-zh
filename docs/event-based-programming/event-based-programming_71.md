# 第 12 章 案例研究 2：流水线化 HTTP 服务

**509**

**客户端机器**

**HTTP**

**应用程序**

**服务器**

流水线化请求与响应

**HTTP**

**应用程序**

**HttpService**

**服务器**

**HTTP**

**应用程序**

**服务器**

**远程**

**服务器**

**图 12-1.** *HttpService 支持多个客户端，每个客户端发送流水线化请求。*

每个客户端必须能够向任意远程服务器发送请求。那些并发发送到同一服务器的请求必须被流水线化。自定义的`Sequence-Number`HTTP 头字段必须携带一个值，该值对于每个请求都是不同的。使用此头的请求应类似于清单 12-1。

**清单 12-1.** *使用 Sequence-Number 头的简单 HTTP 请求*
```
POST /MyPath/MyResource HTTP/1.1
Host: 192.168.0.2:8020
Sequence-Number: 1
Connection: Keep-Alive
Content-Length: 9

MyMessage
```

HTTP 请求必须使用`POST`动词，后跟资源路径。本案例研究中的代码将忽略该路径，但通常你会使用路径来指示要执行的请求类型。路径的最后一个单词可能是一个命令代码。根据 HTTP 规范，所有头行都以回车/换行（`CR/LF`）组合终止。HTTP 头以空行结束，再次以`CR/LF`对终止，因此头实际上由两个`CR/LF`对终止。HTTP 请求的其余部分是消息体。HTTP `Content-Length`头仅指消息体的长度（以字节为单位）。

服务器返回一个响应，其序列号与请求相同。清单 12-2 显示了一个简单的响应。

**清单 12-2.** *包含 Sequence-Number 头的简单 HTTP 响应*
```
HTTP/1.1 200 OK
Sequence-Number: 1
Content-Length: 10

MyResponse
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**510**

第 12 章 案例研究 2：流水线化 HTTP 服务

`HttpService`必须暴露一个名为`Send`的单一方法，该方法将请求转发到指定的远程服务器并阻塞，直到返回响应。如果在 20 秒内未返回响应，`Send`操作必须超时。如果未发生超时，`Send`方法必须返回响应。多线程客户端必须能够从不同线程并发调用`Send`，并且`HttpService`必须能够同时支持多个客户端。

## 系统设计

需求足够简单，允许你将`HttpService`的所有功能打包到一个组件中。当客户端向远程服务器发送请求时，你需要创建到服务器的连接，发送请求，并等待响应。当响应返回时，你保持连接打开，以防后续请求需要发送到同一服务器。为了管理保持打开的连接，将它们保存在一个连接池中。如果在一段时间内未使用某个连接，则关闭它并将其从池中移除。你可以使用三个基本块来设计`HttpService`，如图 12-2 所示。

**HttpService**

发送到套接字

发送

发送

**通信**

**管理**

从套接字接收

**协调器**

**请求**

**处理器**

获取连接

**连接池**

**管理**

**图 12-2.** *HttpService 的框图*

`CoordinatorRequestHandler`是一个单例对象，它接收传入请求并将其传递给通信管理块。该块管理向远程服务器发送数据/从远程服务器接收数据的所有细节。系统的大部分功能位于通信管理块内部，设计为一个协调器团队。该团队由一个顶层协调器和六个工作线程组成。协调器处理工作线程之间的交互，并与大多数工作线程耦合，如图 12-3 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 12 章 案例研究 2：流水线化 HTTP 服务

**511**

**CoordinatorConnection**

+`Send()`

v

v

v

v

T

T

T

T

vT

**BlockedRequests**

**Receiver**

**Connection**

**HttpRequest**

**HttpResponse**

**HttpResponseHeader**

vT



**图 12-3.** *表示通信管理模块的协调器团队耦合图*

除 `HttpResponse` 之外的所有工作单元彼此完全解耦，并且与系统的其余部分也完全解耦。另一方面，`Coordinator` 与六个工作单元中的五个存在耦合。虽然完全可以将系统设计为 `Coordinator` 与工作单元解耦，但我选择保持 `Coordinator` 的耦合状态，以避免引入必要的独立构建器和绑定器而分散您的注意力。在本案例研究中，`Coordinator` 直接构建并绑定工作单元，以避免引入不必要的复杂性。

`Coordinator` 暴露了一个名为 `Send` 的公共方法。当 `CoordinatorRequestHandler` 调用此方法时，`Coordinator` 会利用工作单元来执行任务。值得注意的是，`HttpService` 支持并发操作，但所有工作单元均不包含任何线程逻辑。

工作单元完全不知道它们在哪个线程中运行。`Coordinator` 处理所有线程细节，使工作单元能够仅专注于特定任务，而无需考虑这些任务相对于系统其余部分的执行时机。

当 `Coordinator` 团队建立与远程服务器的连接时，该连接会保持打开状态并保存在连接池中。除非连接空闲超过一定时间，否则它们会一直保留在池中。管理连接池和监控空闲连接的任务被分配给一个名为 `CoordinatorConnectionPool` 的协调器，该协调器没有工作单元。`Coordinator` 使用内部的 `Hashtable` 来保存活动连接的集合。现在，您可以看到系统的完整信号图，如图 12-4 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**512**

第 12 章 ■ 案例研究 2：一个流水线化的 HTTP 服务

**nse**

**r**

**de**

**espo**

**a**

**He**

**tpR**

**Ht**

W

r

be

th

m

g

u

en

ceN

ntL

uen

nte

qe

Co

S

Get

Get

r

de

a

nseHe

spo

e

R

Http

**st**

**s**

**ed**

**er**

**tion**

**nse**

**que**

**iv**

d

**uest**

**ec**

d

ecte

**pRe**

**nn**

**Block**

**o**

nn

**Req**

**espo**

**Rece**

ecte

**C**

**Htt**

sco

Idle

**tpR**

Conn

Di

On

OnReceive

**Ht**

W1

W

W3

W4

W5

On

On

r

bem

ivity

u

ct

e

e

N

ct

A

ed

ov

iv

st

d

st

m

t

p

n

a

le

t

nce

ect

nne

e

dd

to

L

nect

Po

A

Re

Ge

Ru

S

Id

Rece

Ge

ue

le

te

q

sco

ect

e

a

Conn

Di

IsId

nn

tS

Upd

Co

Discon

Ge

r

r

est

u

q

Re

ttp

H

ests

u

q

e

R

cked

o l B

ver

cei

Re

se

spon

HttpRe

on

ecti

nn

Co

Idle

nse

ndle

ndle

**tor**

iver

spo

a

a

**a**

**ion**

**n**

ce

Rele

ectH

ectH

**di**

**ect**

Re

nd

**or**

a

**onn**

H

Conn

Disconn

end

**Co**

**C**

S

C3

ct

*e*

nne

w

*ic*

dle

sco

Ne

IsI

Di

*ervS*

*ttp*

**l**

n

io

ct

e

n

on

C

r o t a

n i d

oor

C

**o**

*H*

**r**

**o**

**to**

**P**

**a**

*lete*

**in**

**ion**

*p*

endS

**ect**

**oordC nn**

**Co**

C

*the com*

nioct

*m of*

ne

*ra*

on

*g*

tCe

*a*

G

*l dia*

on

ecti

nn

Co

or

t a

din

or

Co

ol

nPo

io

nect

on

C

tor

a

n

di

or

Co

*ign*

**r**

*e s*

**to**

*h*

**a**

**ler**

*T*

**in**

**uest**

**nda**

**oord**

**Req**

**H**

**C**

**re 12-4.**

endS

C1

**Figu**

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 12 章 ■ 案例研究 2：一个流水线化的 HTTP 服务

**513**

序列图有助于了解系统如何处理客户端请求。图 12-5 显示了顶层序列。

```
RequestHandler          CoordinatorConnectionPool          CoordinatorConnection
GetConnection()
调用者线程被
Send()
阻塞，直到响应
返回或发生超时。
Response()
```

**图 12-5.** *系统的顶层序列图*

该图未显示 `CoordinatorConnection` 如何使用系统中的其他对象来实际发送请求和处理响应。图 12-6 中的序列图显示了这一更低层次的细节。

低层图揭示了相当多的活动。也许令人惊讶的是，各个对象相当简单。从右向左发送的信号是作为事件通知发送的。所有工作单元的关注点都非常集中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**514**

第 12 章 ■ 案例研究 2：一个流水线化的 HTTP 服务

```
CoordinatorConnection          Connection          BlockedRequests
Send()
Connect()
Create()
Receiver
Run()
LastActivity()
Create()
HttpRequest
Post()
```



`Add()`

`客户端请求`

`线程在此处被阻塞。`

`Idle()`

`Response()`

`Create()`

`HttpResponse`

`Get()`

`Create()`

`HttpResponseHeader`

`GetContentLength()`

`GetSequenceNumber()`

`GetSequenceNumber()`

`GetSemaphoreFor()`

`Unblock Request Thread()`

`Remove()`

`Response()`

**图 12-6.** *系统的底层时序图* **管理连接池**

当与远程服务器建立连接时，该连接会保存在一个连接池中。后续发往同一主机的请求会复用该连接。连接使用一次后，可能不再需要。由于不希望无限期地保持空闲连接，需要记录连接的最后使用时间。如果连接在一定时间内未被使用，则关闭它并将其从池中移除。使用一个后台线程定期检查池中的空闲连接。图 12-7 中的活动图展示了连接池系统的基本操作。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**515**

`检查空闲连接`

`创建 CoordinatorConnectionPool`

`创建 HTTP 请求`

**图 12-7.** *管理连接池*

创建 `CoordinatorConnectionPool` 时，会实例化一个 `ConnectionPool`，并创建一个单独的线程来检查空闲连接。该线程在系统的整个生命周期内运行。

图 12-8 展示了连接池系统的类图。

**CoordinatorConnectionPool**

`Pool`

**Hashtable**

键是主机地址。

值是 `CoordinatorConnection`。

`+GetConnection()`

`RemoveIdleConnections()`

**图 12-8.** *ConnectionPool 团队的类图* 调用 `CoordinatorConnectionPool.GetConnection` 时需要指定目标主机的地址。如果池中没有到该主机的连接，可以通过实例化 `CoordinatorConnection` 来创建一个新的连接 `Coordinator` 团队。该类在内部建立并控制连接 `Coordinator` 团队。连接池实现为一个 `Hashtable`，其键是主机地址，值是指向管理该主机连接的 `CoordinatorConnection` 的引用。主机地址可以是 IP 地址（例如 `"127.0.0.1"`）或 DNS 地址（例如 `"www.myhost.com"`）。

清单 12-3 和清单 12-4 展示了 `CoordinatorConnectionPool` 的 C# 和 VB .NET 实现。

**清单 12-3.** *CoordinatorConnectionPool 的 C# 实现*

```
public class CoordinatorConnectionPool
{
    Thread idleConnectionMonitorThread;
    Hashtable pool = new Hashtable(); // 键是主机地址，
                                      // 值是 ConnectionCoordinator

    public CoordinatorConnectionPool()
    {
        idleConnectionMonitorThread =
            new Thread(new ThreadStart(RemoveIdleConnections));
        idleConnectionMonitorThread.IsBackground = true;
        idleConnectionMonitorThread.Start();
    }

    [www.it-ebooks.info](http://www.it-ebooks.info/)

    **516**

    第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

    void RemoveIdleConnections()
    {
        while (true)
        {
            lock(this)
            {
                DoRemoveIdleConnections();
            }
            Thread.Sleep(10000); // 等待 10 秒
        }
    }

    private void DoRemoveIdleConnections()
    {
        // 在迭代过程中不允许从集合中移除元素，
        // 因此我们创建原始集合的一个克隆。
        // 然后遍历克隆，但从原始集合中移除元素
        Hashtable clonedHashtable = pool.Clone() as Hashtable;
        foreach (string hostAddress in clonedHashtable.Keys)
        {
            CoordinatorConnection coordinator =
                clonedHashtable[hostAddress] as CoordinatorConnection;
            if (coordinator.IsIdle)
            {
                pool.Remove(hostAddress);
                coordinator.Disconnect();
            }
        }
    }

    TimeSpan rxTimeout = new TimeSpan(0, 0, 20); // 二十秒

    public CoordinatorConnection GetConnection(string theHostAddress)
    {
        CoordinatorConnection coordinator;
        lock(this) // 不让其他线程进入
        {
            if (pool.Contains(theHostAddress))
                coordinator = pool[theHostAddress] as CoordinatorConnection;
            else
            {
                coordinator = new CoordinatorConnection(theHostAddress,
                                                       rxTimeout);
                pool.Add(theHostAddress, coordinator);
            }
        } // 允许其他线程进入
        return coordinator;
    }
}
```



