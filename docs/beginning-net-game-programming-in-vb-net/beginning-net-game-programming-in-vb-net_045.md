# 第 2 章

让我们回顾一下游戏对象是什么。

```
Protected Enum GameObjects
    Mushroom = 0
    Empty = 1
    Branch = 3
    Netterpillar = 4
End Enum
```

并非偶然，当你定义这个枚举时，你按照碰撞优先级的升序排列了游戏对象。当你检查周围的对象时，值最低的是首选对象：蘑菇优于空白空间，而这两者都优于会导致死亡的碰撞。你可以利用这一点，通过检查毛毛虫头部当前位置周围位置的最低值（使用`min`函数），来简化最佳对象的选择。

```
BestObject = CType(Math.Min(Math.Min(Math.Min( _
    CInt(ArrGameField(CurrentLocation.X + 1, CurrentLocation.Y)), _
    CInt(ArrGameField(CurrentLocation.X - 1, CurrentLocation.Y))), _
    CInt(ArrGameField(CurrentLocation.X, CurrentLocation.Y + 1))), _
    CInt(ArrGameField(CurrentLocation.X, CurrentLocation.Y - 1))), _
    GameObjects)
```

一旦选定了最佳对象，你就可以将其与当前方向上的下一个对象进行比较；如果它们相同（可能存在两个或更多最优对象），你选择保持当前方向，以使毛毛虫的移动不那么飘忽不定。

最后一步是添加一些随机行为，使移动不那么可预测，并且不易陷入无限循环；例如，如果没有随机成分，毛毛虫可能会在游戏场地中永远绕圈。在你的测试中，任何超过 10%的随机性都可能导致飘忽不定的行为（记住，你每秒要选择多次新方向）；介于 0 到 5 之间的值会产生良好的结果。

```
Public Function ChooseNetterpillarDirection _
    (ByVal CurrentLocation As Point, ByVal CurrentDirection As Sprite.CompassDirections) _
    As Sprite.CompassDirections

    Dim ChooseNetterpillarDirection_result As Sprite.CompassDirections = 0
    Dim BestObject As GameObjects
    Dim NextObject As GameObjects = 0

    Select Case CurrentDirection
        Case Sprite.CompassDirections.East
            NextObject = ArrGameField(CurrentLocation.X + 1, CurrentLocation.Y)
        Case Sprite.CompassDirections.West
            NextObject = ArrGameField(CurrentLocation.X - 1, CurrentLocation.Y)
        Case Sprite.CompassDirections.South
            NextObject = ArrGameField(CurrentLocation.X, CurrentLocation.Y + 1)
        Case Sprite.CompassDirections.North
            NextObject = ArrGameField(CurrentLocation.X, CurrentLocation.Y - 1)
    End Select

    '选取最低值 - 蘑菇或空白
    BestObject = CType(Math.Min(Math.Min(Math.Min( _
        CInt(ArrGameField(CurrentLocation.X + 1, CurrentLocation.Y)), _
        CInt(ArrGameField(CurrentLocation.X - 1, CurrentLocation.Y))), _
        CInt(ArrGameField(CurrentLocation.X, CurrentLocation.Y + 1))), _
        CInt(ArrGameField(CurrentLocation.X, CurrentLocation.Y - 1))), _
        GameObjects))

    ' 如果当前方向等于最佳方向，
    ' 则保持当前方向
    If NextObject = BestObject Then
        ChooseNetterpillarDirection_result = CurrentDirection
    Else
        ' 选择最佳对象的方向
        If BestObject = ArrGameField(CurrentLocation.X + 1, CurrentLocation.Y) Then
            ChooseNetterpillarDirection_result = Sprite.CompassDirections.East
        Else
            If BestObject = ArrGameField(CurrentLocation.X - 1, CurrentLocation.Y) Then
                ChooseNetterpillarDirection_result = _
                    Sprite.CompassDirections.West
            Else
                If BestObject = ArrGameField(CurrentLocation.X, _
                    CurrentLocation.Y + 1) Then
                    ChooseNetterpillarDirection_result = _
                        Sprite.CompassDirections.South
                Else
                    If BestObject = ArrGameField(CurrentLocation.X, _
                        CurrentLocation.Y - 1) Then
                        ChooseNetterpillarDirection_result = _
                            Sprite.CompassDirections.North
                    End If
                End If
            End If
        End If
    End If

    ChooseNetterpillarDirection_result = _
        RandomDirection(CurrentLocation, ChooseNetterpillarDirection_result)
    Return ChooseNetterpillarDirection_result
End Function
```

为了编写在前述代码最后一行调用的`RandomDirection`方法，你只需从 0 到 100 中随机选取一个数字，如果它小于`RandomPercent`属性，则为毛毛虫选择一个新的移动方向。下一个代码示例展示了此方法的完整代码。

```
Private Shared Rand As New Random

Public Function RandomDirection(CurrentLocation As Point, _
    ChooseCompassDirections As Sprite.CompassDirections) _
    As Sprite.CompassDirections

    Dim RandomDirection_result As Sprite.CompassDirections
    Dim X As Integer = Rand.Next(0, 100) 'Rnd(1)*100

    RandomDirection_result = ChooseCompassDirections

    If X < RandomPercent Then
        Select Case ChooseCompassDirections
            Case Sprite.CompassDirections.East
                ' 尝试其他方向
                If ArrGameField(CurrentLocation.X, CurrentLocation.Y + 1) <= _
                    GameObjects.Empty Then
                    RandomDirection_result = _
                        Sprite.CompassDirections.South
                Else
                    If ArrGameField(CurrentLocation.X, CurrentLocation.Y - 1) <= _
                        GameObjects.Empty Then
                        RandomDirection_result = Sprite.CompassDirections.North
                    Else
                        If ArrGameField _
                            (CurrentLocation.X - 1, CurrentLocation.Y) <= _
                            GameObjects.Empty Then
                            RandomDirection_result = _
                                Sprite.CompassDirections.West
                        End If
                    End If
                End If

            Case Sprite.CompassDirections.West
                ' 尝试其他方向
                If ArrGameField(CurrentLocation.X, _
                    CurrentLocation.Y + 1) <= GameObjects.Empty Then
                    RandomDirection_result = Sprite.CompassDirections.South
                Else
                    If ArrGameField(CurrentLocation.X, _
                        CurrentLocation.Y - 1) <= GameObjects.Empty Then
                        RandomDirection_result = _
                            Sprite.CompassDirections.North
                    Else
                        If ArrGameField(CurrentLocation.X + 1, _
                            CurrentLocation.Y) <= GameObjects.Empty Then
                            RandomDirection_result = _
                                Sprite.CompassDirections.East
                        End If
                    End If
                End If

            Case Sprite.CompassDirections.North
                ' 尝试其他方向
                If ArrGameField(CurrentLocation.X, _
                    CurrentLocation.Y + 1) <= GameObjects.Empty Then
                    RandomDirection_result = Sprite.CompassDirections.South
                Else
                    If ArrGameField(CurrentLocation.X + 1, _
                        CurrentLocation.Y) <= GameObjects.Empty Then
                        RandomDirection_result = Sprite.CompassDirections.East
                    Else
                        If ArrGameField(CurrentLocation.X - 1, _
                            CurrentLocation.Y) <= GameObjects.Empty Then
                            RandomDirection_result = _
                                Sprite.CompassDirections.West
                        End If
                    End If
                End If

            Case Sprite.CompassDirections.South
                ' 尝试其他方向
                If ArrGameField(CurrentLocation.X, _
                    CurrentLocation.Y - 1) <= GameObjects.Empty Then
                    RandomDirection_result = Sprite.CompassDirections.North
                Else
                    If ArrGameField(CurrentLocation.X + 1, _
                        CurrentLocation.Y) <= GameObjects.Empty Then
                        RandomDirection_result = _
                            Sprite.CompassDirections.East
                    Else
                        If ArrGameField(CurrentLocation.X - 1, _
                            CurrentLocation.Y) <= GameObjects.Empty Then
                            RandomDirection_result = _
                                Sprite.CompassDirections.West
                        End If
                    End If
                End If
        End Select
    End If
End Function
```



