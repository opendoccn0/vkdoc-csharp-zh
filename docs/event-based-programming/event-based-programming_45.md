# 289

支持双向通信，因此接收者可以通过其读取的同一管道将信息发送回发送者。

代码清单 8-18 展示了发送者的 Object Pascal 实现。Object Pascal 直接调用 Win32 API 来创建和操作管道。C++程序会进行完全相同的调用。我没有在此示例中使用 C#，因为.NET Framework 不支持传统管道。取而代之的是一个名为*远程处理框架*的完整基础设施，它以面向对象的方式提供了更多功能。

**代码清单 8-18.** *使用 Object Pascal 通过管道触发事件*

```pascal
type

TSender = class

private

NotificationPipe: THandle;

public

constructor Create;

destructor Destroy; override;

procedure FireEvent;

end;

implementation

constructor TSender.Create;

const

PipeName = '\\.\pipe\mynamedpipe';

AccessMode = PIPE TYPE MESSAGE or PIPE READMODE MESSAGE or PIPE WAIT;
MaxPipeInstances = 2;

InBufferSize = 4096;

OutBufferSize = 0;

ClientTimeout = NMPWAIT USE DEFAULT WAIT;

NoSecurityAttributes = nil;

begin

NotificationPipe := CreateNamedPipe(PipeName, PIPE ACCESS OUTBOUND, AccessMode, MaxPipeInstances,

OutBufferSize, InBufferSize,

ClientTimeout, NoSecurityAttributes);

end;

destructor TSender.Destroy;

begin

CloseHandle(NotificationPipe);

end;

procedure TSender.FireEvent;

var

BytesWritten: Cardinal;

Payload, ErrorMessage: String;

Success: Boolean;

begin

if NotificationPipe = INVALID HANDLE VALUE then

Exit;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

