# 排版后的内容

`_uiControl.Invoke(New MessageHandler(AddressOf DoFireMessage), _`

`New Object() {theMessage})` End Sub

Sub `DoFireMessage(ByVal theMessage As String)`

RaiseEvent `OnMessage(theMessage)`

End Sub

#End Region

End Class

[www.it-ebooks.info](http://www.it-ebooks.info/)

