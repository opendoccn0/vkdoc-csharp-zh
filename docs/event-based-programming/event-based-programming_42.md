# 286

## 第 8 章 ■ 事件触发的机制

**代码清单 8-17.** *在 VB .NET 中使用编号文件触发事件*

```vbnet
Public Class Sender

Private sharedDirectory As String

Private fileNumber As Integer = 0

Public Sub New(ByVal theSharedDirectory As String)

sharedDirectory = theSharedDirectory

If Not System.IO.Directory.Exists(theSharedDirectory) Then

System.IO.Directory.CreateDirectory(theSharedDirectory)

End If

End Sub

Public Sub FireEvent(ByVal thePayload As String)

Dim tempFileName As String = sharedDirectory + "\temp"

' 创建临时文件

Dim writer As New System.IO.StreamWriter(tempFileName)

writer.WriteLine(thePayload)

writer.Close()

Dim fileName As String = String.Format("{0}\File{1:000}", sharedDirectory, fileNumber)

' 重命名文件

System.IO.File.Move(tempFileName, fileName)

fileNumber += 1

If fileNumber > 999 Then

fileNumber = 0

End If

End Sub

End Class

Public Class Receiver

Public terminationRequested As Boolean

Private sharedDirectory As String

Private fileNumber As Integer = 0

Public Sub New(ByVal theSharedDirectory As String)

sharedDirectory = theSharedDirectory

End Sub

Public Sub Run()

While Not terminationRequested

WaitForNotifications()

End While

End Sub

Public Sub WaitForNotifications()

WaitForFile()

System.Threading.Thread.Sleep(10)

End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 8 章 ■ 事件触发的机制

