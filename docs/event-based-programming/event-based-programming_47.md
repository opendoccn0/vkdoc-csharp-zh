# 排版后的文本

发送方使用 Windows API 方法 `CreateNamedPipe` 打开一个只写管道。要触发事件，发送方使用 Windows API 方法 `WriteFile` 像写入文件一样向管道写入数据。Object Pascal 接收方的实现如清单 8-19 所示。

**清单 8-19.** *使用 Object Pascal 通过管道接收通知*

```
type
  TReceiver = class
  private
    NotificationPipe: THandle;
  public
    constructor Create;
    destructor Destroy; override;
    procedure Run;
    procedure DoRun;
    function WaitForNotifications: String;
    procedure HandleEvent(ThePayload: String);
  end;

implementation

constructor TReceiver.Create;
const
  PipeName = '\\.\pipe\mynamedpipe';
  PipeAccess = GENERIC_READ;
  NoPipeSharing = 0;
  NoSecurityAttributes = nil;
  DefaultPipeAttributes = 0;
  NoTemplateFile = 0;
begin
  NotificationPipe := CreateFile(PipeName, PipeAccess, NoPipeSharing, NoSecurityAttributes, OPEN_EXISTING,
    DefaultPipeAttributes, NoTemplateFile);
end;

destructor TReceiver.Destroy;
begin
  CloseHandle(NotificationPipe);
end;

procedure TReceiver.Run;
begin
  while NotificationPipe <> INVALID_HANDLE_VALUE do
    DoRun;
end;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 8 章 ■ 事件触发机制

**291**

```
procedure TReceiver.DoRun;
var
  Payload: String;
begin
  Payload := WaitForNotifications;
  if (Payload <> '') then
    HandleEvent(Payload);
  Sleep(10);
end;

function TReceiver.WaitForNotifications : String;
var
  Buffer: Pointer;
  BufferSize, BytesRead: Cardinal;
begin
  Result := '';
  if not PeekNamedPipe(NotificationPipe, nil, 0, nil, @BufferSize, nil) then Exit;
  if (BufferSize = 0) then
    Exit;
  GetMem(Buffer, BufferSize);
  ReadFile(NotificationPipe, Buffer^, BufferSize, BytesRead, nil);
  Result := String(Buffer);
  FreeMem(Buffer, BufferSize);
end;

procedure TReceiver.HandleEvent(ThePayload: String);
begin
  // 处理通知
end;

end.
```

接收方使用 Windows API 方法 `CreateFile` 连接到一个现有管道。Windows API 方法 `PeekNamedPipe` 是一种非阻塞方法，用于检查管道中是否有数据。方法 `ReadFile` 像读取文件一样从管道读取数据。你可以配置管道，使其在没有数据可用时阻塞读取操作。

如果存在多个订阅者，前面描述的简单设计将无法工作。一种解决方案是为每个订阅者使用单独的管道。此类实现的细节超出了本书的范围。

## 信号量

你可以使用信号量在同一台机器上运行的进程或线程之间发送通知。信号量是操作系统内核对象，应谨慎用于发送通知，并且仅适用于以下情况：

- 当速度很重要时
- 当无法使用共享内存时
- 当无法使用管道时
- 当通知类型数量较少时
- 当发送方和接收方数量较少时
- 当通知不携带有效载荷时

你可以将信号量与带外数据结合使用，以支持携带有效载荷的通知。

> **注意：** 关于信号量和带外数据的讨论，请参见第 3 章的“信号量”部分。

每个主要平台都有自己风格的信号量实现。例如，.NET Framework 有一个名为 `AutoResetEvent` 的二进制信号量类。该类公开了 `Set` 和 `WaitOne` 两个方法，分别用于发出信号和测试信号量。图 8-18 中的示意图展示了如何使用 `AutoResetEvent` 信号量发送不带有效载荷的通知。清单 8-20 展示了一个 C# 实现。

**图 8-18.** *使用二进制信号量传递通知*

**清单 8-20.** *使用 C# 二进制信号量在线程之间触发事件*

```
public class Sender
{
    AutoResetEvent semaphore;

    public Sender(AutoResetEvent theSemaphore)
    {
        semaphore = theSemaphore;
    }

    void FireEvent()
    {
        semaphore.Set();
    }
}
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

