# 290

## 第 8 章 ■ 事件触发的机制

```pascal
Payload := 'Notification Payload';

Success := WriteFile(NotificationPipe, PChar(Payload)^,

Length(Payload), BytesWritten, nil);

if not Success then

ErrorMessage := SysErrorMessage(GetLastError);

end;

end.
```



