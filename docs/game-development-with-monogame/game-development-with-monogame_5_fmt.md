# 7. 游戏状态与游戏手柄输入

你已经完成了游戏的基础部分，现在需要围绕它进行构建。你不能让玩家直接置身于游戏中途，而且你希望玩家不仅能用键盘还能用更多设备来游戏。让我们创建一个主菜单，并为游戏手柄控制器编写代码。先从游戏手柄输入检测开始。

## 手柄检测

MonoGame 原生支持框架中的 Xbox 360 手柄，因此你将使用它来映射游戏输入。由于你的游戏主要只有两个按钮和三个方向，实际上只需要编程控制模拟摇杆、方向键以及四个正面按钮（`A`、`B`、`X` 和 `Y`）。让我们写一些代码来实现这一点。在 `GameRoot.cs` 文件中，位于全局变量区域的 `InputManager` 类引用下方添加这行代码：

```csharp
GamePadCapabilities capabilities = GamePad.GetCapabilities(PlayerIndex.One);
```

然后在更新方法中，将以下代码逻辑放入你的游戏。你需要更新每个按钮以及方向键和左摇杆，使玩家角色能够左右移动、跳跃和攻击：

```csharp
#region Controller Input
if (capabilities.IsConnected)
{
    AnimStates();
    GamePadState state = GamePad.GetState(PlayerIndex.One);
    if (state.IsButtonDown(Buttons.B))
    {
        AnimState = 3;
    }
    if (state.IsButtonDown(Buttons.Y))
    {
        AnimState = 3;
    }
    if (state.IsButtonDown(Buttons.A) && !player.hasjumped)
    {
        player.position.Y -= 14;
        player.gravity = -7.5f;
        player.hasjumped = true;
    }
    if (state.IsButtonDown(Buttons.X) && !player.hasjumped)
    {
        player.position.Y -= 14;
        player.gravity = -7.5f;
        player.hasjumped = true;
    }
    if (state.IsButtonDown(Buttons.DPadLeft) && !player.isCollidingside)
    {
        flip = true;
        AnimState = 1;
        player.position.X -= player.speed;
        CameraPos.X -= player.speed;
        hearts.Positions[0].X -= player.speed;
        hearts.Positions[1].X -= player.speed;
        hearts.Positions[2].X -= player.speed;
    }
    if (state.IsButtonDown(Buttons.DPadRight) && !player.isCollidingside)
    {
        flip = false;
        AnimState = 1;
        player.position.X += player.speed;
        CameraPos.X += player.speed;
        hearts.Positions[0].X += player.speed;
        hearts.Positions[1].X += player.speed;
        hearts.Positions[2].X += player.speed;
    }
    if (capabilities.HasLeftXThumbStick)
    {
        //Moves player with the Thumbstick
        if (state.ThumbSticks.Left.X > 0.5f && !player.isCollidingside)
        {
            flip = false;
            AnimState = 1;
            player.position.X += player.speed;
            CameraPos.X += player.speed;
            hearts.Positions[0].X += player.speed;
            hearts.Positions[1].X += player.speed;
            hearts.Positions[2].X += player.speed;
        }
    }
}
#endregion
```

如果你在游戏中运行这段代码，你会发现现在插入 Xbox 手柄后，玩家角色可以移动了！

MonoGame 所做的是检测你的 Xbox 360 手柄驱动程序（一种用于操作或控制连接到计算机的特定类型设备的计算机程序），并启动你的程序以接收手柄的输入。

我们测试了其他设备，有趣的是 PlayStation 4 的手柄也可以使用。请注意，并非所有手柄都一样，你可能需要进行一些调整，才能使你的手柄输入检测功能配合每个手柄的 `.dll` 文件正常工作。

接下来，我们继续讲解切换屏幕。

## 游戏状态

目前在你的代码中，只有一个默认游戏状态来渲染主关卡。由于你的游戏比较简单，实际上只需要几个游戏状态来渲染：一个主菜单、一个玩家死亡时的屏幕，以及一个玩家获胜时的屏幕。

主菜单非常简单。你将整个 `GameRoot` 类包装在一个 `Boolean` 中。将该 `Boolean` 设置为 `false`，然后当你按下 `Enter` 键开始游戏时，游戏会像这样绘制出来：

```csharp
public class GameRoot : Game
{
    bool gameStarted = false;
    protected override void Update(GameTime gameTime)
    {
        if (Keyboard.GetState().IsKeyDown(Keys.Enter))
            gameStarted = true;
    }
}
```

`gameStarted` 这个布尔值在整个 `GameRoot` 类中都会用到。当该布尔值为 `false` 时，你只显示背景以及一段提示文字，告诉玩家按下 `Enter` 键开始游戏。

```csharp
protected override void Update(GameTime gameTime)
{
    if (!gameStarted)
    {
        string title = "Mini Man";
        string startText = "Press Enter To Start";
        _spriteBatch.Draw(background, new Vector2(0, 0), Color.White);
        _spriteBatch.DrawString(font, title, new Vector2(150, 200), Color.Black);
        _spriteBatch.DrawString(font, startText, new Vector2(115, 220), Color.Black);
    }
}
```

接下来，你使用 `playerisDead` 布尔值来更新玩家和按键，以处理玩家死亡的情况。

```csharp
if(!playerisDead)
{
    player.Update(gameTime);
}
```

你可以使用另一个布尔值 `playerWon`，在 `GameRoot` 的 `Draw()` 方法中，当玩家击败武士首领时阻止玩家移动并显示一些文字。你还需要更新 `GameRoot` 的 `Update()` 方法，以便在 `playerWon` 设置为 `true` 时阻止玩家移动：

```csharp
Update(GameTime gameTime)
{
    ...
    if (!playerisDead || !playerWon)
    {
        player.Update(gameTime);
    }
}
Draw(GameTime gameTime)
{
    ...
    if (playerWon)
    {
        string Won = "Congrats, you won!";
        _spriteBatch.DrawString(font, Won, CameraPos, Color.Black);
    }
}
```

## 结论

本章简要但重要地介绍了如何实现简单的游戏状态。在下一章中，你将学习如何为游戏添加粒子效果和音效，使其更加完善，并最终发布你的游戏！