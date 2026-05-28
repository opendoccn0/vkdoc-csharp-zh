# 第 9 章 ■ 构建你的第一个 2D 游戏

- 检查玩家是否已射出泡泡
- 更新主角和环境
- 允许主角将相机向右平移

```csharp
public void UpdateGamePlay(GameTime gameTime)
{
    mDistantTraveled = (int)mHero.PositionX / 20;
    if (mHero.HasLost())
    {
        mCurrentGameState = GameStates.Dead;
        AudioSupport.PlayACue("Break");
        InitializeGameOverScreen();
        return;
    }
    bool shootBubbleShot = (InputWrapper.Buttons.A == ButtonState.Pressed);
    mHero.Update(gameTime, InputWrapper.ThumbSticks.Left, shootBubbleShot);
    mEnvironment.Update(mHero);

    #region hero moving the camera window
    float kBuffer = mHero.Width * 5f;
    float kHalfCameraSize = Camera.Width * 0.5f;
    Vector2 delta = Vector2.Zero;
    Vector2 cameraLL = Camera.CameraWindowLowerLeftPosition;
    Vector2 cameraUR = Camera.CameraWindowUpperRightPosition;
    const float kChaseRate = 0.05f;
    if (mHero.PositionX > (cameraUR.X - kHalfCameraSize))
    {
        delta.X = (mHero.PositionX + kHalfCameraSize - cameraUR.X) * kChaseRate;
    }
    Camera.MoveCameraBy(delta);
    #endregion
}
```

5. 最后，实现绘制函数，根据当前游戏状态绘制游戏。在游戏进行状态中，记得打印出已行进的距离和主角的大小。

```csharp
public void DrawGame()
{
    switch (mCurrentGameState)
    {
        case GameStates.StartScreen:
            if(mSplashScreen != null)
                mSplashScreen.Draw();
            break;
        case GameStates.Playing:
            mEnvironment.Draw();
            mHero.Draw();
            FontSupport.PrintStatus("Distance: " + mDistantTraveled
                + " Size: " + mHero.HeroSize, null);
            break;
        case GameStates.Dead:
            if (mGameOverScreen != null)
                mGameOverScreen.Draw();
            break;
    }
}
```

![](img/index-265_1.jpg)

恭喜！你已经完成了整个《鱼食》游戏！如本章前面所述，这个游戏并不简单，但也算不上太复杂。图 9-2 展示了你在玩《鱼食》游戏时应该看到的示例。

**图 9-2.** 完成的《鱼食》游戏示例画面

## 游戏批评与扩展

现在整个游戏已经实现，构建并运行代码来试玩一下。尝试看看你能行进多远，然后看看能否打破那个距离。游戏给你留下了什么印象？是过于简单了吗？

难度如何？趣味性如何？你对这些问题的回答都与你的游戏创作息息相关。总的来说，我们希望你已经看到这个游戏远非完美。事实上，游戏中有许多可以改进的地方。这些方面包括游戏玩法、界面、控制、特效、主题、美术、音效，甚至代码本身。

如果你有任何可以在这些方面改进游戏的想法，放手去实现吧！如果你想不出可以改进的方面，可以试试以下建议之一。

- 内容！游戏总是可以加入更多内容，比如敌人类型、食物类型、主角角色类型，甚至环境类型。
- 游戏玩法和功能！这可以包括相机缩放、主角或敌人的技能，或者食物增益效果。
- 特效！通常最好的游戏都有很棒的特效，比如令人满意的音效或粒子效果。
- 控制！控制方式直观吗？有没有更自然的游戏方式？别扭的控制常常会削弱游戏的趣味性。
- 代码质量和可读性！代码总是可以改进的！能否对某些部分进行重构或优化以提供更简洁的实现方式？

请记住，某些改动可能会影响游戏的其他部分。例如，如果你要实现相机缩放功能，在缩小视图时你可能会发现环境的行为不再符合预期。不过，我们鼓励你扩展并实现自己的想法，即使不在这款游戏中，也许可以在你自己的游戏中实现。这款游戏中可能有某些内容适用于你一直在思考的游戏。那太棒了！

借鉴那个部分，或者运用你所学到的知识，开始创作有趣且富有挑战性的 2D 游戏吧！

## 设备部署与游戏发布

本书中一直使用的 `MonoGame` 框架是专为跨平台库而设计的。秉承“一次编写，随处运行”的理念，该框架目前支持大多数流行的操作系统，包括运行 Linux、Windows、iOS 和 Android 的设备。这意味着一旦你开发了一款游戏，你就能在这些设备上构建并运行同一款游戏。

归根结底，游戏是为玩家以及所有可能欣赏我们努力的人而制作的。发布游戏曾经只有绝对的专业人士才能做到。幸运的是，近来各大厂商纷纷开放市场，这意味着任何人都可以参与并自行发布自己的游戏！

结合 `MonoGame` 的跨平台支持，这意味着你最终将能够在 `MonoGame` 支持的所有平台上发布游戏。在撰写本书时，尽管 `MonoGame` 跨平台部署机制完全可以运行，但它仍在经历重大变化。我们鼓励有兴趣的读者访问 `MonoGame` 网站 [http://www.monogame.net](http://www.monogame.net/) 获取最新信息。

此外，有兴趣的读者还应查阅各厂商的自发布指南：

• iOS: [`developer.apple.com/appstore/guidelines.html`](http://developer.apple.com/appstore/guidelines.html)
• Android: [`developer.android.com/tools/publishing/publishing_overview.html`](http://developer.android.com/tools/publishing/publishing_overview.html)
• Windows Phone: [`http://developer.windowsphone.com/en-us/publish`](http://developer.windowsphone.com/en-us/publish)

每家厂商通常都有各自不同的许可协议要求你签署，有期望你的游戏遵守的用户界面设计指南（例如字体、字号），有期望你对游戏进行的测试级别，有你的游戏所需的机器能力和设备传感器的文档，以及对于移动设备上的游戏，还需要文档说明你的游戏将访问哪些玩家隐私信息（例如位置信息等）以及这些信息将如何使用。请查阅上述网站了解每家厂商的详细要求。

最后，我们再次强调，本书只关注构建游戏的技术层面。正如第 1 章所述，技术知识是打造有趣游戏的重要前提，但并非唯一因素。

我们认为，一般来说，在尝试构建自发布游戏之前，最好先熟悉游戏设计相关的主题（请参阅第 1 章中的推荐参考资源），因为其中提出的理念和概念是有价值的工具，能帮助你充分发挥自己的创意。事实上，你拿起这本书的原因很可能就是你脑子里有许多游戏创意在打转。游戏设计过程旨在帮助你记录这些想法，并实现从想法到真实游戏内容和机制的跨越。

最后，记得享受这个过程！制作游戏不是一件轻而易举的事，但如果你享受看到自己的想法变成现实的过程，那么所有的付出都是值得的。希望借助本书所学知识，你现在可以开始创建自己的 2D 游戏之旅。祝你好运，并享受构建和玩你的第一款游戏的乐趣！