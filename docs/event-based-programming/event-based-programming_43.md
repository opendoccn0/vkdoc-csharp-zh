# 287

```vbnet
Sub WaitForFile()

Dim fileName As String = String.Format("{0}\File{1:000}", sharedDirectory, fileNumber)

If Not System.IO.Directory.Exists(sharedDirectory) Then Return
If Not System.IO.File.Exists(fileName) Then Return

' 读取共享文件

Dim reader As New System.IO.StreamReader(fileName)

Dim payload As String = reader.ReadLine()

reader.Close()

' 删除文件

System.IO.File.Delete(fileName)

' 更新文件编号

fileNumber += 1

If (fileNumber > 999) Then

fileNumber = 0

End If

FireNotificationReceived(payload)

End Sub

Public Event OnNotificationReceived(ByVal thePayload As String)
Sub FireNotificationReceived(ByVal thePayload As String)

RaiseEvent OnNotificationReceived(thePayload)

End Sub

End Class

Public Class SharedFileSystem

Dim receiverThread As System.Threading.Thread

Dim sharedDirectory As String = "c:\MyDirectory"

Dim sender As Sender

Dim receiver As Receiver

Public Sub New()

sender = New sender(sharedDirectory)

receiver = New receiver(sharedDirectory)

Dim entryPoint As New System.Threading.ThreadStart(AddressOf receiver.Run)
receiverThread = New System.Threading.Thread(entryPoint)

receiverThread.Start()

End Sub

Public Sub [Stop]()

' 停止订阅者线程

receiver.terminationRequested = True

End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

