# 第 8 章 ■ 事件触发的机制

**293**

```csharp
public class Receiver
{
    AutoResetEvent semaphore;
    public Receiver(AutoResetEvent theSemaphore)
    {
        semaphore = theSemaphore;
    }
    public void WaitForEvents()
    {
        while (true)
        {
            semaphore.WaitOne(); // 此调用会阻塞，直到信号量被触发
            // 收到通知...
        }
    }
}
```

假设发送方和接收方在同一进程的不同线程中运行。`Sender` 和 `Receiver` 对象都持有共享信号量的引用。当 `Sender` 希望触发事件时，它通过调用 `Set` 方法来触发信号量。`Receiver` 对象则调用信号量的 `WaitOne` 方法来阻塞并等待传入的通知。

上述示例的一个问题是，`AutoResetEvent` 是一个二进制信号量，因此它只支持两种状态。如果在发送方触发事件之前信号量已被设置，则意味着有一条待处理的通知尚未被接收方读取。发送方需要等待接收方清除信号量后才能触发新事件；否则，接收方会错过第一条通知。这里需要的是一个常规信号量，它管理一个内部计数器，用于存储待处理通知的数量。图 8-19 中的示意图展示了如何使用该信号量。

发送方
信号量
接收方
`WaitOne`
触发事件
触发信号
接收方解除阻塞

## 图 8-19. 使用常规信号量传递通知

此图与使用二进制信号量的图之间的区别在于触发事件时调用的信号量方法。对于常规信号量，调用 `Signal` 操作来递增信号量的内部计数器。这样，发送方无需等待接收方读取通知，可以随意触发事件。清单 8-21 和清单 8-22 展示了 Object Pascal 的实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**294**

## 清单 8-21. 使用 Object Pascal 信号量触发事件

```pascal
unit Publisher;

interface

uses
  Windows, SysUtils, Classes;

type
  TSender = class
  private
    NotificationSemaphore: THandle;
  public
    constructor Create;
    destructor Destroy;
    procedure FireEvent;
  end;

implementation

constructor TSender.Create;
var
  InitialCount: LongInt;
  MaximumCount: LongInt;
begin
  InitialCount := 0;
  MaximumCount := 1000;
  NotificationSemaphore :=
    CreateSemaphore(nil, InitialCount,
                    MaximumCount,
                    'MyNotificationSemaphore');
end;

destructor TSender.Destroy;
begin
  CloseHandle(NotificationSemaphore);
end;

procedure TSender.FireEvent;
begin
  ReleaseSemaphore(NotificationSemaphore, 1, nil);
end;

end.
```

## 清单 8-22. 使用 Object Pascal 信号量接收通知

```pascal
unit Subscriber;

interface

uses
  Windows, SysUtils, Classes;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**295**

```pascal
type
  TReceiver = class
  private
    NotificationSemaphore: THandle;
  public
    constructor Create;
    procedure Run;
    procedure HandleEvent;
  end;

implementation

constructor TReceiver.Create;
var
  InitialCount: LongInt;
  MaximumCount: LongInt;
begin
  InitialCount := 0;
  MaximumCount := 1000;
  NotificationSemaphore := CreateSemaphore(nil, InitialCount,
                                           MaximumCount,
                                           'MyNotificationSemaphore');
end;

procedure TReceiver.Run;
begin
  while True
  do begin
    WaitForSingleObject(NotificationSemaphore, INFINITE); // 永久等待
    HandleEvent;
  end;
end;

procedure TReceiver.HandleEvent;
begin
  // 处理通知
end;

end.
```

发送方调用 Windows API 方法 `ReleaseSemaphore` 来触发信号量。这个方法名有些令人遗憾，因为它似乎暗示释放信号量所使用的资源。恰恰相反，它递增与给定信号量关联的内部计数器，从而释放下一个在该信号量上等待的线程。线程通过调用 Windows API 方法 `WaitForSingleObject` 来等待信号量被触发。该调用会测试信号量，如果没有待处理的通知，则阻塞。

### 通知所有订阅者