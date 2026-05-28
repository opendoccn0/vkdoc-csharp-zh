# 11. 奖励与变现

目前来看，你的小游戏可以认为是完整的。在早期电脑游戏时代，你会四处推销它，找到一家出版商，由他们负责包装、营销和零售商来销售你的游戏。作为开发者，你可能只能看到零售价的大约 5%；对于一个 20 美元的游戏（独立开发者的典型价格），这意味着 50 美分，最多一美元。随着互联网变得无处不在，独立开发者有可能以零售价的一半在线销售自己的游戏，并绕过出版商。这也意味着没有了营销，因此销量相应下降。为了满足需求，Valve 推出了 Steam，这是一个在线出版商或商店，既销售他们自己的游戏，也销售来自独立开发者的经过批准的游戏（意味着他们监控质量）。

当移动市场对独立开发者变得可行时，情况再次发生了变化。游戏价格下降了，所以我们的独立开发者又回到了每款游戏 50 美分或一两美元的收入。当然，不同之处在于市场规模呈指数级增长。出版商让位给了“商店”，苹果、谷歌和微软成为各自平台的店主。

然后有趣的事情发生了。开发者开始免费提供他们的游戏，并寻找其他方式从中获取收入。起初，这很简单，比如免费提供第一关，然后对后续关卡收费。接着出现了应用内购买（IAP）。购买内容可以是角色的新服装、更好的武器、更强大的法术，甚至是游戏内货币，用于购买游戏玩法中的物品。第三种变现方案是应用内广告，形式为视频广告，当第三方公司看到持续管理付费广告位置和内容的机会时，这成为可能。如果玩家观看完整广告，他们通常会获得奖励。更好的是，开发者会因为玩家观看和/或点击广告而赚钱。

底线是，作为游戏设计师，你现在必须考虑如何将变现融入你的游戏。在本章中，你将创建一个游戏内商店，让玩家能够购买使游戏更容易获胜的道具。

## 应用内购买

为了吸引玩家使用你的游戏内“商店”，你将提供两种特权。第一种让玩家能够将香蕉助推器移动到他们选择的位置。由于助推器常常既是帮助也是阻碍，这个功能将相当便宜。高价物品将是一种从棋盘上移除薄荷糖的方法。此外，除了这两种物品购买，你还将让玩家购买游戏货币——`tipCoins`。为了鼓励玩家继续游戏，每次完成一个游戏棋盘，他们都会获得 `tipCoins` 奖励。快速完成时间将获得额外金币奖励。

### 持久化数据

虽然将玩家数据（如统计数据、购买记录和高分，或本例中的低分）存储在服务器上超出了本书的范围，但你至少会追踪以下三个项目的当前总数：玩家账户中的 `tipCoins` 数量、玩家已购买的香蕉移动机会数量，以及已购买的薄荷糖移除次数。后两项在使用时需要相应调整。

#### 管理新数据

奖励系统需要几个变量来追踪这些额外数据。为了给玩家一个有趣的视觉呈现，香蕉移动功能将用一辆装满香蕉皮的手推车来表示。薄荷糖则会被第 4 章中手持武器的守卫角色碾碎（摧毁）。

1.  打开 `Persistent` 脚本。

2.  添加以下变量：

```csharp
    // 追踪以下数据：
    internal float cash = 0f; // 口袋里的现金
    internal int wheelbarrows = 3; // 可用的香蕉移动器
    internal int candyCrushers = 3; // 可用的薄荷糖粉碎器
    // 奖励
    internal float winCash = 10f; // 默认获胜奖金
    internal float timeBonus = 5f; // 快速通关奖励
    private float timeThreshold = 100; // 获得速度奖励的最大允许秒数
    // 价格
    internal float wbPrice = 10f; // 每个香蕉移动器/手推车的价格
    internal float crusherPrice = 75; // 每次粉碎薄荷糖的价格
    internal float coinPrice = 0.99f; // tipCoins 的购买价格
    internal int coinAmount = 50; // 每次购买获得的硬币数量
```

3.  添加一个函数来计算赢得游戏后获得的 `tipCoins`：

```csharp
    public void CalculateWinCash (float winTime) {
    // 游戏已获胜
    float bonusCash = 0;
    print (winTime + " < ? " + timeThreshold);
    if (winTime < timeThreshold) bonusCash += timeBonus;
    cash = cash + winCash + bonusCash;
    print ("账户现金 = " + cash);
    }
```

每次游戏完成时，你都需要调用这个函数。在处理游戏完成的函数中，即 `PathCellManager` 的 `ProcessWinner` 函数里，你将在 `GameHUD` 停止计时器后立即获取时间。然后，你将把这个时间发送回 `Persistent` 脚本进行处理，如果时间足够快，就会添加奖励。`PathCellManager` 脚本需要能够与 `Persistent` 脚本通信。

4.  打开 `PathCellManager` 脚本并添加以下变量：

```csharp
    private Persistent persistent;
```

5.  在 `Start` 函数中为变量赋值：

```csharp
    persistent = GameObject.FindWithTag("Holder").GetComponent();
```

6.  在 `ProcessWinner` 函数中，`gameHUD.ToggleTimer` 这行代码下方，添加以下内容：

```csharp
    persistent.CalculateWinCash(gameHUD. GetGameTime ());
```

7.  在 `GameHUD` 脚本中，创建一个新的 `GetGameTime` 函数，用于返回当前已用时间：

```csharp
    public float GetGameTime () {
    float endTime = Time.timeSinceLevelLoad  - startTime;
    return endTime;
    }
```

8.  打开 `Board Level` 场景。

9.  保存脚本，并根据需要停用 `Spinners` 和 `Boosters`。

10. 通过快速和慢速完成几次游戏来测试，并在测试时检查状态行。

提示

请记住，奖励时间阈值是 100 秒，而游戏显示的是分钟和秒，所以慢速意味着超过 1 分 40 秒。

应该鼓励玩家再次游戏，因此你需要向他展示当前拥有的 `tipCoins` 数量，以及稍后展示可用的手推车和粉碎器数量。

1.  从 `Chapter11 Assets` 文件夹中，导入 `GUIExtras.unitypackage`。

2.  在层级视图中，展开 `Game Level GUI`，以便看到 `Canvas` 对象。

3.  从 `Prefabs` 文件夹中，将 `Rewards Panel` 预制体拖到 `Canvas` 上。现在你应该有了一组漂亮的标签、按钮和开关，可以让玩家随时了解最新信息（图 11-1）。

![A323847_1_En_11_Fig1_HTML.jpg](img/A323847_1_En_11_Fig1_HTML.jpg)

图 11-1. 新的奖励和货币化 GUI 对象

这些新的 GUI 对象将由 `HUD Manager` 的 `GameHUD` 脚本管理。

4.  向 `GameHUD` 脚本添加以下变量：

```csharp
    //GUI
    public Text cashValue;
    public Text barrowCount;
    public Text crusherCount;
    Persistent persistent;
```

5.  在 `Start` 函数中找到并赋值 `persistent`：

```csharp
    persistent = GameObject.FindWithTag("Holder").GetComponent();
```

6.  保存脚本，并将相应的 GUI 对象（`TC Value`、`Count B` 和 `Count C`）分配给 `Game HUD` 的新参数。

7.  在 `PathCellManager` 脚本的 `ProcessWinner` 函数中，`persistent.CalculateWinCash` 这行代码下方，添加以下内容：

```csharp
    gameHUD.UpdateTipCash();
```

8.  回到 `GameHUD` 脚本，添加这个函数：

```csharp
    public void UpdateTipCash () {
    cashValue.text = persistent.cash.ToString();
    }
```

既然你已经在 `gameHUD` 中，让我们也在关卡开始时更新现金标签。

9.  在 `Start` 函数中，在 `persistent` 被赋值之后，添加对新函数的调用：

```
UpdateTipCash();
```

10. 注释掉 Persistent 脚本中 `CalculateWinCash` 函数里的 `print` 语句。

11. 保存脚本和场景，并测试玩家在完成路径后获得的 tipCoins 数量。

## 创建已购买功能

在创建商店之前，你将添加让玩家移动香蕉以及召唤守卫清除薄荷糖的功能。对于这两个场景，你将有机会使用一些有价值的 Unity 技术。香蕉移动器将利用将光标位置转换为世界坐标的功能。守卫则让你有机会指挥一个动画角色。

### 移动香蕉

用户可以通过点击并拖拽的方式在棋盘上移动香蕉。首先要做的是尝试对香蕉进行一些测试拾取。你可以先使用 `Destroy` 方法，因为这是查看拾取是否生效最快速、最直观的方式（而且比 `print` 语句更有趣）。

1.  打开“棋盘层级”场景，如果你之前关闭了香蕉皮，请将其激活。

2.  打开 `HotSpotBoosters` 脚本。

3.  添加一个 `OnMouseDown` 函数：

```
void OnMouseDown () {
    Destroy(gameObject);
}
```

4.  保存脚本并尝试拾取香蕉。没有任何反应。实际上，重新排列游戏棋子时，最好先暂停游戏。

5.  点击暂停，再次尝试拾取。仍然没有反应。问题在于你有两个大型碰撞体拦截了拾取操作。让我们找出这些碰撞体。

6.  关闭 2D 模式并选择“棋盘组”。蓝色的小工具是音频，你可以忽略它们，或者在“小工具”菜单下关闭图标。“棋盘组”有一个用于倾斜棋盘的大型球体碰撞体，而“活动区域”（“棋盘组”的子对象）也覆盖了相当大的区域。

7.  停止播放模式，关闭这两个对象的碰撞体，然后再次测试。

这一次，拾取的香蕉消失了。当“棋盘组”和“活动区域”的碰撞体关闭时，拾取功能生效。你可以在 `GameHUD` 的 `PauseToggle` 函数中关闭它们。

1.  删除 `OnMouseDown` 函数。

2.  打开 `GameHUD` 脚本。

3.  添加两个变量：

```
public Collider boardGroupCollider;
public Collider liveZoneCollider;
```

4.  在 `PauseToggle` 函数中，在 `if` 子句的顶部（暂停被关闭的地方）启用它们，并在 `Else` 子句的底部禁用它们：

```
public void PauseToggle () {
    if (isPaused) {
        boardGroupCollider.enabled = true;
        liveZoneCollider.enabled = true;
        //print("Unpaused");
        tiltBoard.allowTilt = true;
        Time.timeScale = 1.0f;
        isPaused = false;
    }
    else {
        //print("Paused");
        tiltBoard.allowTilt = false;
        Time.timeScale = 0.0f;
        isPaused = true;
        boardGroupCollider.enabled = false;
        liveZoneCollider.enabled = false;
    }
}
```

5.  保存脚本，将两个对象分配给两个新变量，并重新打开它们的碰撞体。

6.  测试并尝试拾取棋盘上的某些方块。

回到第 7 章，当时你在创建路径时，方块会对拾取操作做出响应。你添加了 `FIXME` 注释，提醒自己稍后处理这个功能。`BaseCells`、`PathCells` 和 `PathCellManager` 脚本中都有 `FIXME`。`Fixme`（关键字不区分大小写）可以通过 `// Todo` 和 `// Fixme` 来存储任务，这些任务随后会出现在 MonoDevelop、Xamarin Studio 和 Visual Studio 的任务视图中。让我们找到 `FIXME` 注释的代码并将其禁用。

1.  打开脚本，使用搜索选项查找 `FIXME`。

2.  注释掉 `PathCellManager` 脚本中标记有 `FIXME` 的部分，以及另外两个脚本中整个 `OnMouseDown` 函数。

接下来可能出现一个奇怪的问题。如果你在暂停状态下停止播放模式，你在暂停期间关闭的碰撞体将不会被重置！如果你再次启动游戏，棋盘将无法倾斜。无论这与时间缩放代码还是其他因素有关，为了测试目的，你需要确保碰撞体被正确重置。

最合理的解决方案是在游戏过程中负责开关碰撞体的同一个脚本（即 `GameHUD` 脚本）的 `Start` 函数中初始化这些对象。但这有一个问题。如果带有碰撞体的对象尚未加载到场景中，其状态将不会被更改。

虽然你可以将代码单独添加到各个对象中，但将其保留在 `GameHUD` 脚本中会让你有机会研究脚本的执行顺序。如果 `GameHUD` 脚本最后被评估，其他对象应该有足够的时间加载。让我们测试碰撞体的状态，看看发生了什么：

1.  点击播放，然后在暂停模式下停止。来自“棋盘组”和“活动区域”的两个碰撞体很可能会被关闭。

2.  点击播放并检查两个碰撞体。它们的状态没有被重置。你将无法倾斜棋盘。

3.  在 `GameHUD` 脚本的 `Start` 函数底部，添加以下代码：

```
//重置碰撞体状态
boardGroupCollider.enabled = true;
liveZoneCollider.enabled = true;
```

4.  保存脚本。

5.  从“编辑”菜单中，选择“项目设置” ➤ “脚本执行顺序”。

6.  将 `GameHUD` 脚本拖到“默认时间”框中。`GameHUD` 脚本会自动被分配一个在默认时间之后 100 毫秒的时间（图 11-2）。

![A323847_1_En_11_Fig2_HTML.jpg](img/A323847_1_En_11_Fig2_HTML.jpg)

图 11-2. `GameHUD` 脚本设置为在默认时间之后执行

7.  将时间改为 -100 并观察结果（图 11-3）。

![A323847_1_En_11_Fig3_HTML.jpg](img/A323847_1_En_11_Fig3_HTML.jpg)

图 11-3. `GameHUD` 脚本设置为在默认时间之前执行 现在脚本显示在默认时间之上，因此它将首先被执行。

8.  将时间改回 100 并点击“应用”。

9.  通过在播放模式下停止游戏并检查两个碰撞体来测试结果。退出播放模式时，它们很可能会被关闭。

10. 再次点击播放，并在弹珠落下后检查两个碰撞体。这一次它们应该被正确启用。

现在是时候再次开始思考移动平台和桌面平台之间的差异了。在移动平台上没有鼠标，你可能会认为没有 `OnMouseDown`。Unity 实际上实现了允许触摸与鼠标按下配合工作的功能，但并不推荐这样做。为了遵循 Unity 的建议，你在创作时将使用鼠标，但代码也需要能够处理触摸。你将不再使用 `OnMouseDown`，而是在 `Update` 函数中检测鼠标按钮活动，并将其发送到触摸处理函数。

1.  创建一个新脚本 `PlayerMovable`。

2.  添加以下变量：

```
private bool isDragging = false;
private Camera theCamera;
private Transform currentBananaPeel;
```

3.  在 `Start` 函数中，找到摄像机：

```
theCamera = Camera.main;
```

4.  在 `Update` 函数中，添加初步的触摸代码：

```
// 处理原生触摸事件
foreach (Touch touch in Input.touches) {
    HandleTouch(touch.fingerId, touch.position, touch.phase);
}
```

这段代码会检查触摸事件。触摸可能包含多个手指，因此事件存储在一个数组中。`fingerId` 告诉你手指的编号（ID 0 是第一次触摸）。触摸还包括屏幕位置 `touch.position`。

5.  同样在 `Update` 函数中，添加以下代码：

```
// 从鼠标事件模拟触摸事件
if (Input.touchCount == 0) {
}
```

在桌面上，除非你使用的是支持触摸屏的显示器，否则 `touch.count` 将始终等于 0，因此现在你可以检查鼠标按钮事件。

6.  在条件语句内部添加鼠标按钮代码：
```

```
if (Input.GetMouseButtonDown(0)) {
    HandleTouch(10, Input.mousePosition, TouchPhase.Began);
}
if (Input.GetMouseButton(0)) {
    HandleTouch(10, Input.mousePosition, TouchPhase.Moved);
}
if (Input.GetMouseButtonUp(0)) {
    HandleTouch(10, Input.mousePosition, TouchPhase.Ended);
}
```

按钮 0 是鼠标左键。请注意，所有代码都重定向到了触摸处理函数 `HandleTouch`，以及对应的 `TouchPhase` 类型：`Began`、`Moved` 和 `Ended`。

7.  添加 `HandleTouch` 函数：

```csharp
private void HandleTouch(int touchFingerId, Vector2 touchPosition, TouchPhase touchPhase) {
    switch (touchPhase) {
        case TouchPhase.Began:
            // 鼠标按下或手指触摸
            print("touch down");
            break;
        case TouchPhase.Moved:
            // 鼠标或手指移动
            print("moving");
            break;
        case TouchPhase.Ended:
            // 鼠标或手指抬起
            print("mouse up");
            break;
    }
}
```

`switch` 语句让你可以避免使用嵌套的 `if` 语句。

8.  保存脚本并将其添加到 HUD Manager。

9.  点击 Play 并测试拾取操作，同时检查状态行或控制台。

到目前为止，代码还相当通用。下一步是让它仅在初始拾取或触摸位置下有**香蕉皮**时做出反应。为此，你将使用射线投射。`HandleTouch` 函数将从屏幕空间的鼠标或触摸位置向场景中投射射线。

在 `TouchPhase.Began` 情况下，射线投射会查找名为 Banana Peel 的对象。当找到时，它会将其指定为当前拖拽对象，并打开 `isDragging` 标志。

在 `TouchPhase.Moved` 情况下，射线投射会查找 Board Surface 对象（你稍后将创建它）。如果找到，香蕉皮会被移动到射线与 Board Surface 的交点。

在 `TouchPhase.Ended` 情况下，`isDragging` 标志会被设置为 `false`。

1.  在 `HandleTouch` 函数的顶部，声明射线投射变量：

```csharp
Ray ray = theCamera.ScreenPointToRay(touchPosition);
RaycastHit[] hits;
int i = 0;
```

第一行还通过使用传入 `HandleTouch` 函数的鼠标按下或触摸位置来计算射线。

2.  在 `TouchPhase.Began` 情况下，识别香蕉皮命中并启动 `isDragging` 标志：

```csharp
case TouchPhase.Began:
    // 鼠标按下或手指触摸
    print("touch down");
    hits = Physics.RaycastAll(ray);
    while (i < hits.Length) {
        RaycastHit hit = hits[i];
        if (hit.collider.name == "Banana Peel") {
            isDragging = true;
            currentBananaPeel = hit.collider.transform;
            return;
        }
        i++;
    }
    break;
```

3.  在 `TouchPhase.Moved` 情况的顶部，添加以下代码：

```csharp
if(!isDragging) return;
```

4.  在 `TouchPhase.Ended` 情况的顶部，添加以下代码：

```csharp
isDragging = false;
```

5.  由于 Unity 复制命名的变化，请确保你的三个香蕉皮都命名为 Banana Peel。提示：或者，你可以使用 `hit.collider.name.StartsWith(“Banana Peel”)` 或 `.Contains(“Banana Peel”`)。

6.  保存脚本并测试。如果你在点击时位于香蕉皮上方，控制台应显示“moving”输出。否则，在鼠标抬起之前不会显示任何消息。既然你可以看到代码识别了香蕉皮，就可以重新定位它们了。射线投射代码类似，但这次它会查找与 Board Surface 对象（你稍后将创建它）的交点，然后将香蕉皮移动到命中点。

7.  在 `TouchPhase.Moved` 情况下，在 `return` 行下方添加以下代码：

```csharp
hits = Physics.RaycastAll(ray);
while (i < hits.Length) {
    RaycastHit hit = hits[i];
    if (hit.collider == boardSurfaceCollider) {
        Vector3 temp = new Vector3 (currentBananaPeel.position.x ,currentBananaPeel.position.y, currentBananaPeel.position.z);
        temp = hits[i].point;
        currentBananaPeel.position = temp;
    }
    i++;
}
break;
```

每次命中都会检查是否与 Board Surface 对象的碰撞体（`RaycastHit` 存储的信息之一）发生碰撞。创建一个临时的 `Vector3` 变量来保存拥有此脚本的对象的当前变换。命中点位置被赋值给 `temp` 变量，并且对象被设置到新位置。`While` 循环继续遍历数组，递增 `i` 变量。

8.  可以随意注释掉任何剩余的 `print` 语句。

在测试新代码之前，你必须创建 Board Surface。棋盘实际上比棋盘瓦片低，因此你将创建一个简单的四边形来拦截射线。它将有一个网格碰撞体，并且作为额外的好处，它还能防止玩家将香蕉移出瓦片网格。在常规游戏过程中，必须关闭四边形的碰撞体，否则弹珠将无法在棋盘上平滑滚动。

1.  从 3D Object 子菜单中，创建一个四边形并将其命名为 Board Surface。

2.  将其绕 x 轴旋转 90 度以与棋盘对齐，然后缩放以匹配瓦片区域（大约 20 × 20）。

3.  将其定位在与瓦片顶部大致相同的高度（图 11-4）。

![A323847_1_En_11_Fig4_HTML.jpg](img/A323847_1_En_11_Fig4_HTML.jpg)

图 11-4.

与瓦片顶部对齐的 Board Surface 对象

4.  关闭其网格渲染器组件，并将其放入 Board Group。

5.  在 GameHUD 脚本中，为 Board Surface 的碰撞体添加一个变量：

```csharp
Collider boardSurfaceCollider;
```

6.  在 `Start` 函数中查找并赋值：

```csharp
boardSurfaceCollider = GameObject.Find("Board Surface").GetComponent();
```

7.  在 `TogglePause` 的 `if(isPaused)` 子句中将其关闭：

```csharp
boardSurfaceCollider.enabled = false;
```

8.  并在 `else` 子句中将其打开：

```csharp
boardSurfaceCollider.enabled = true;
```

9.  保存脚本。Board Surface 的碰撞体也必须添加到 PlayerMovable 脚本中。

10. 在 PlayerMovable 脚本中，添加一个变量来保存 Board Surface 的碰撞体：

```csharp
public Collider boardSurfaceCollider;
```

11. 并在 `Start` 函数中查找并赋值：
```

# 实现香蕉皮移动功能

在 `GameHUD` 脚本中与其他两个碰撞体一起初始化，以确保其状态在启动时已重置：

```
boardSurfaceCollider.enabled = false;
```

13. 保存脚本并测试。

玩家现在可以在棋盘上拖拽香蕉皮了。

通过再添加一个条件，你可以将功能限制为仅在暂停模式下可用。如果不在暂停模式下，可以忽略整个 `Update` 函数，因此你需要一个变量来存储当前状态。

1.  将以下变量添加到 `PlayerMovable` 脚本：

```
internal bool isPaused = false;
```

2.  在 `Update` 函数的顶部，添加以下代码：

```
if(!isPaused) return;
```

`GameHUD` 脚本管理暂停状态，因此每当暂停状态改变时，它必须通知 `PlayerMovable` 脚本。两个脚本都在 `HUD Manager` 对象上，因此可以快速找到。

3.  在 `GameHUD` 脚本中，添加以下变量：

```
PlayerMovable playerMovable;
```

4.  在 `Start` 函数中赋值：

```
playerMovable = GetComponent();
```

5.  在 `PauseToggle` 函数的 `isPaused` 子句中，添加以下代码：

```
playerMovable.isPaused = false;
```

6.  在 `PauseToggle` 函数的 `else` 子句中，添加以下代码：

```
playerMovable.isPaused = true;
```

7.  保存脚本并测试。

触摸/鼠标按下操作运行良好。

好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

接下来的任务是，让每个购买的“移动”道具（香蕉皮移动事件）只允许使用一次。当玩家点击香蕉时，可用数量就会减少。`PlayerMovable` 脚本需要与 `Persistent` 脚本通信以更新数量，并与 GUI 对象通信以更新 UI 中的数量。当数量降至 0 时，必须阻止拾取操作。

1.  在 `PlayerMovable` 脚本的顶部，添加以下代码：

```
using UnityEngine.UI;
```

2.  添加以下变量：

```
private Persistent persistent;
private Text barrowCount;
```

3.  在 `Start` 函数的底部对它们进行赋值：

```
persistent = GameObject.Find("Holder").GetComponent<Persistent>();
barrowCount = GameObject.Find ("Count B").GetComponent<Text>();
```

4.  在 `TouchPhase.Began` 的 case 中，`isDragging = true` 的上方，添加以下代码：

```
if(persistent.wheelbarrows == 0) return; // 没有更多道具了
```

5.  在 `isDragging = true` 的下方，添加以下代码：

```
persistent.wheelbarrows --; // 减少道具数量
barrowCount.text = persistent.wheelbarrows.ToString();// 更新 UI
```

6.  测试新的拾取功能。数量会减少，但仍需在关卡开始时在 GUI 中初始化该数量。让我们在 `GameHUD` 中处理这个问题。

7.  在 `GameHUD` 中，添加以下方法：

```
public void UpdateBarrow () {
barrowCount.text = persistent.wheelbarrows.ToString();
}
```

8.  并在 `Start` 函数中调用它：

```
UpdateBarrow ();
```

9.  运行并测试新功能。

10.  可以随意在 `Persistent` 脚本中测试不同的数值。

接下来，你需要防止玩家意外移动香蕉。当玩家激活香蕉移动按钮（本例中为开关）时，“选中标记”（一个轮廓）应该亮起，表示他处于可移动模式。一旦你获得了对轮廓的访问权限，如果数量降至 0，你还可以禁用该开关并阻止玩家移动更多香蕉皮。开关对象的图形由父对象的 `Toggle` 组件 `Wheelbarrows` 管理。

1.  在 `PlayerMovable` 脚本和 `GameHUD` 脚本中，添加以下变量：

```
private Toggle barrowToggle;
```

2.  在两个 `Start` 函数中找到并赋值它：

```
barrowToggle = GameObject.Find("Wheelbarrows").GetComponent<Toggle>();
```

3.  在 `TouchPhase.Began` 的 case 中，修改第一个条件，使其包含对开关状态的检查：

```
if(persistent.wheelbarrows == 0 || barrowToggle.isOn == false) return; // 没有更多道具或未激活
```

一旦所有香蕉都被拾取，该开关应被禁用。

4.  在该部分最后的 `return` 语句上方，添加以下代码：

```
if (persistent.wheelbarrows == 0) barrowToggle.interactable = false; // 禁用开关
```

并且，如果不是在暂停模式下，开关的交互状态应被禁用。

5.  在 `GameHUD` 脚本的 `PauseToggle` 的 `isPaused` 部分中，添加以下代码：

```
barrowToggle.interactable = false; // 禁用开关
```

6.  在 `else` 部分中，添加以下代码：

```
if (persistent && persistent.wheelbarrows != 0) barrowToggle.interactable = true; // 如果数量不为 0 且 persistent 在场景中，则启用开关
```

添加对 `persistent` 的检查是为了防止在退出时出错，因为此时 `Holder` 对象（带有 `Persistent` 脚本）可能已从场景中移除。

7.  同样在 `Start` 函数中禁用该开关：

```
barrowToggle.interactable = false; // 禁用开关
```

8.  保存脚本并进行测试。请记住，在移动香蕉皮之前，你必须先打开按钮。

9.  更改 `Persistent` 脚本中的初始 `Wheelbarrow` 数量并再次测试，以确保它在多种情况下都能正常工作，然后将其设置为 3。

香蕉功能在大多数情况下表现良好。现在的挑战是使其适用于游戏手柄。

## 为游戏手柄适配香蕉皮移动功能

让我们首先评估游戏手柄的功能，然后看看哪些可以输入到触摸代码中，这样你就不必重复编写其余代码。同时，你还需要注意不要干扰基本的 UI 导航。

触摸或鼠标按下很容易；你可以使用按钮按下。游戏手柄的按钮 0 和 3 已分别用于“提交/确认”和“弹珠跳跃”。Unity 还预映射了按钮 1 作为“取消”。鼠标松开表示释放香蕉皮，因此这是一个关键功能。对于拖拽功能，你将使用右缓冲键（RB）。

主要的挑战是没有指针，因此无法获取点击或拖拽的位置。为此，你将创建一个自定义光标（或指针），可以通过左摇杆移动。在香蕉移动期间，棋盘已经被冻结，因此左摇杆可以腾出来用于这个附加功能，而右摇杆继续管理 UI 导航。

该模式的起点是玩家点击 `Wheelbarrows` 按钮时。当自定义光标移动时，你将使用一种图像；当它拖拽香蕉皮时，你将使用一个透明度较低的版本。这将帮助玩家知道他们何时成功拾取了一个香蕉皮。

1.  确保你的游戏手柄已激活。

2.  选择 `GameObject` ➤ `UI` ➤ `Image` 来创建一个图像。

3.  将其命名为 `Pointer`。从 `Rewards` 资源中，加载 `WB_Pointer` 作为其精灵（Sprite）。

4.  点击“保持宽高比”（Preserve Aspect），并将矩形变换（Rect Transform）的宽度和高度设置为 70。

## 基本指针设置

1.  复制 `Pointer`，将其命名为 `PointerWorking`，然后将其拖到 `Pointer` 上，使其成为 `Pointer` 的子对象。
2.  加载 `WB_Pointer Faded` 精灵作为其精灵。

## 通过游戏手柄移动指针

现在，让我们看看如何通过游戏手柄让它移动。

1.  创建一个新脚本并将其命名为 `CustomPointer`。
2.  添加用于调整速度的变量：
    ```
    public float speed = 200f;
    ```
3.  在 `Update` 函数中，添加移动图像的代码：
    ```
    transform.Translate (Vector2.right * speed * Time.deltaTime * Input.GetAxis ("Horizontal2"));
    transform.Translate (Vector2.up * speed * Time.deltaTime * Input.GetAxis ("Vertical2"));
    ```
4.  保存脚本并将其添加到 `Pointer` 对象上。
5.  点击“播放”并操作左摇杆。精灵会移动，棋盘也会移动。让我们尝试在暂停期间移动它。
6.  导航到暂停开关，点击 A 按钮暂停动作。
7.  现在使用左摇杆尝试移动精灵。没有任何反应，因为你正在 `GameHUD` 脚本中使用 `Time.timeScale = 0` 来暂停大部分动作。`Time.deltaTime` 受到影响，因为时间缩放为 0 意味着没有增量（变化）。幸运的是，有一种简单的方法可以覆盖它。
8.  在两行 `transform.Translate` 代码中，将 `Time.deltaTime` 改为 `Time.unscaledDeltaTime`。
9.  保存脚本并在暂停期间测试精灵移动。

这次，棋盘保持静止，当你使用左摇杆时，精灵会移动。

## 在暂停期间运行动画

你现在可能想知道是否也有办法覆盖动画的 0 时间缩放暂停。事实证明，有一种方法可以做到，而且非常简单。因为游戏对象上的动画与你已编写脚本的变换是独立的，所以你可以在暂停期间让它们继续动画。

1.  停止播放模式并打开 `Prefabs` 文件夹。
2.  选择 `Spinner`，在动画器（Animator）组件中，将更新模式（Update Mode）更改为“不受时间缩放影响”（Unscaled Time）。
3.  点击“播放”并暂停。现在游戏对象会在原地愉快地播放动画。
4.  停止播放模式，如果你愿意，可以将 `Popper`、`Banana Peel` 和 `Guard` 预制体也设置为“不受时间缩放影响”（Unscaled Time）。

## 优化摇杆死区

让我们回到指针的话题。现在你已经知道它可以通过手柄输入来移动，但还有一个小问题需要注意。将左摇杆的死区值设为 0 对于倾斜面板来说效果很好，但会导致指针在不使用时发生漂移。增大死区值可以阻止漂移，但会在输入处于死区范围内时造成延迟。理想情况下，你希望平滑地提升用于乘以输入的速率，这样当数值在死区范围内时速率较小，超出死区范围时速率较快。如果这类计算涉及的数学让你头疼，那你运气不错。Kickbomb Entertainment 的 Josh Sutphin 在他 Triple Helix 时期写过一篇精彩的博客，解释了死区问题、解决方案的历史，而且最棒的是，他还提供了一段简洁的代码，只需额外几行就能改善手柄摇杆的使用体验。

1.  在自定义指针脚本中，将 `Update` 函数里的两行 `transform.Translate` 代码修改为以下内容：
    ```
    float deadzone = 0.25f; // 这将覆盖输入管理器中设置的 0 值
    Vector2 stickInput = new Vector2(Input.GetAxis("Horizontal2"), Input.GetAxis("Vertical2"));
    if(stickInput.magnitude < deadzone)
        stickInput = Vector2.zero;
    else
        stickInput = stickInput.normalized * ((stickInput.magnitude - deadzone) / (1 - deadzone));
    transform.Translate (Vector2.right * speed * Time.unscaledDeltaTime * stickInput.x);
    transform.Translate (Vector2.up * speed * Time.unscaledDeltaTime * stickInput.y);
    ```
2.  保存脚本，并查看指针移动的巨大改进。接下来，我们将指针功能与 GUI 的其余部分连接起来。

## 与 GUI 连接

1.  在自定义指针脚本的顶部，添加以下内容：
    ```
    using UnityEngine.UI;
    ```
2.  再添加几个变量：
    ```
    public Image pointer;
    public Image pointerWorking;
    public Toggle wheelbarrows;
    bool isActive = false;
    internal bool usingGamepad = false; // 没有可用的手柄
    ```
    `isEnabled` 标志是公开的，因此顶层功能可以由 `GameHUD` 的暂停功能控制。指针只有在暂停期间才应该可见并可移动。
3.  在 `Start` 函数中，检查手柄是否存在：
    ```
    if (Input.GetJoystickNames().Length > 0)
        usingGamepad = true;
    ```
4.  在 `Update` 函数的顶部，检查手柄是否处于活动状态：
    ```
    if (!usingGamepad || !isActive) return;
    ```
5.  创建管理精灵可见性的函数：
    ```
    public void SetPointerState (int state) {
        switch (state) {
            case 0: // 两个图像都不渲染
                pointer.enabled = false;
                pointerWorking.enabled = false;
                break;
            case 1: // 渲染指针
                pointer.enabled = true;
                pointerWorking.enabled = false;
                break;
            case 2: // 渲染工作指针
                pointer.enabled = false;
                pointerWorking.enabled = true;
                break;
        }
    }
    ```
6.  在 `Start` 函数中将精灵初始化为关闭状态：
    ```
    SetPointerState(0); // 关闭两个指针图像
    ```
7.  创建一个函数，供独轮车按钮在被选中时调用：
    ```
    public void ActivatePointer (){
        if(!usingGamepad) return;
        isActive = true;
        SetPointerState(1); // 临时设置
    }
    ```
    只有在游戏暂停时才能选中独轮车按钮，因此如果正在使用手柄，你可以在此处暂时打开指针。

## 测试与拾取功能

1.  保存脚本，并将独轮车开关分配给指针的新独轮车参数。
2.  选中独轮车开关。
3.  创建一个新的 `OnValueChanged` 事件。
4.  将指针拖入作为对象。
5.  选择 `CustomPointer` 脚本及其 `ActivatePointer()` 函数。
6.  点击播放，通过暂停面板、导航到独轮车开关并按下 A 键进行测试。指针精灵现在应该出现在屏幕中央。
7.  使用左摇杆将精灵移动到香蕉皮上。

在完成上述步骤后，你的下一个任务将是使用游戏手柄上的 A 按钮来拾取和放下香蕉皮。两个指针的 `Image` 组件将被打开和关闭，以让玩家了解香蕉皮的状态。

1.  打开 `PlayerMovable` 脚本。
2.  添加以下变量：
    ```
    public bool usingGamepad = false;
    public Transform pointer;
    private Vector2 pointerPosition;
    ```

## 为游戏手柄添加指针控制

`pointer` 变量用于获取其变换组件，而指针位置是触摸代码所需的 (x, y) 格式。为了防止触摸、鼠标和游戏手柄代码相互干扰，你可以使用一种低技术含量的方法来检查玩家是否正在使用游戏手柄。因为桌面系统可能同时连接并激活了游戏手柄，而玩家正在使用鼠标，所以仅检查游戏手柄是否存在是不够的。逻辑如下：焦点从 Pause 切换开关开始。要到达 Wheelbarrow 切换开关，游戏手柄用户必须使用 `Horizontal2` 轴。此检查仅在暂停期间执行，因此影响很小。

### 3. 在 `Update` 函数中检测游戏手柄输入

在 `Update` 函数的顶部，紧接在 `if(!isPaused)` 行下方，添加以下代码：

```
if(Mathf.Abs(Input.GetAxis("Horizontal")) > 0.2f) {
    usingGamepad = true; //
}
```

使用 `Mathf.Abs` 获取输入的绝对值，因此可以同时检查负方向和正方向。请记住，GUI 导航使用的是 `Horizontal` 输入，而不是 `Horizontal2`。

### 4. 在 `Update` 函数中处理游戏手柄光标位置

在 `Update` 函数的底部，添加用于在游戏手柄被使用时查找精灵光标位置的代码：

```
if (usingGamepad) {
    pointerPosition = new Vector2 (pointer.position.x,pointer.position.y);
    if (isDragging) HandleTouch(10, pointerPosition, TouchPhase.Moved);
```

指针的位置被转换为 `Vector2` 值。如果香蕉皮对象被“拾起”，该位置将被发送到触摸代码的 `Moved` 分支。游戏手柄代码使用了 `isDragging` 标志，该标志已在用于拖拽香蕉皮的触摸代码中使用。

### 5. 处理游戏手柄按钮按下

在此下方，添加处理游戏手柄按钮按下的代码：

```
if(Input.GetButtonDown("Submit")) {
    HandleTouch(10, pointerPosition, TouchPhase.Began);
    pointer.GetComponent().SetPointerState(2); // 开启工作指针
}
if(Input.GetButtonUp("Submit")) {
    HandleTouch(10, pointerPosition, TouchPhase.Ended);
    pointer.GetComponent().SetPointerState (1); // 开启常规指针
}
```

### 6. 关闭 `usingGamepad` 条件语句

最后，关闭 `usinggamepad` 条件语句：

```
} // 关闭 usingGamepad 条件语句
```

工作指针精灵不应在确认有效拾取之前被开启，因此你将在 `TouchPhase.Moved` 分支内部开启它。

### 7. 在 `TouchPhase.Began` 分支中开启工作指针

在 `TouchPhase.Began` 分支内部，`currentBananaPeel.position = temp;` 行下方，添加：

```
if (usingGamepad) pointer. GetComponent().SetPointerState(2); // 开启工作指针
```

### 8. 保存并分配脚本

保存脚本，并将 `Pointer` 分配给 `GameHUD` 的 `Player Movable` 组件。

### 9. 测试基本功能

点击 Play 并测试拾取、移动和放下功能。

该功能有点时灵时不灵，因为 `Submit` 按钮按下也会重新拾取当前的 GUI 焦点，即 `Wheelbarrow` 切换开关。稍后你将解决这个问题。

此时玩家有两个选择。他可以继续移动香蕉皮，直到用完所有 `Wheelbarrow`，或者他可以随时取消该模式。这两种情况都需要重置并隐藏指针，并将焦点设置在最合乎逻辑的候选对象上，即 `Pause` 切换开关。让我们创建在虚拟 `Cancel` 按钮被触发时将调用的函数。快速查看 `Input Manager` 会发现，其中一个 `Cancel` 输入被映射到了摇杆按钮 1，即游戏手柄上的 B 按钮。

### 1. 在 `PlayerMovable` 脚本中添加变量

在 `PlayerMovable` 脚本中，添加以下变量以标识 `GameHUD` 脚本：

```
GameHUD gameHUD;
```

### 2. 在 `Start` 函数中赋值

在 `Start` 函数中为其赋值：

```
gameHUD = GameObject.Find("HUD Manager").GetComponent();
```

### 3. 在 `Update` 函数中捕获取消操作

在 `Update` 函数中，在 `usingGamepad` 条件判断的右花括号上方添加一行用于捕获取消操作的代码：

```
if(Input.GetButtonDown("Cancel")) {
    StopMovable ();
}
```

### 4. 创建 `StopMovable` 函数

然后创建新函数：

```
void StopMovable () {
    // 关闭并重置指针
    pointer.GetComponent().ResetPointer();
    // 重置 GUI 焦点
    gameHUD.ResetFocus();
}
```

### 5. 在 `CustomPointer` 脚本中创建 `ResetPointer` 函数

在 `CustomPointer` 脚本中，创建 `ResetPointer` 函数：

```
public void ResetPointer(){
    isActive = false;
    SetPointerState(0); // 关闭两个指针图像
    Vector3 tempPos = new Vector3(transform.position.x, transform.position.y, transform.position.z);
    tempPos.x = Screen.width/2;
    tempPos.y = Screen.height/2;
    transform.position = tempPos;
}
```

为了重置焦点，你需要在 `GameHUD` 中创建 `ResetFocus()` 函数，以便其他脚本可以调用它。这个小任务可能不像你想象的那么简单，但它是游戏流程中的关键部分。首先，你需要一条新的 `using` 语句。

### 1. 打开 `GameHUD` 脚本

打开 `GameHUD` 脚本。

### 2. 添加 `using` 语句

在 `GameHUD` 脚本的顶部，添加以下内容：

```
using UnityEngine.EventSystems;
```

### 3. 添加变量

接下来，添加以下变量：

```
public EventSystem theEventSystem; //
public GameObject newFocus; // 用于 UI 元素被禁用的情况
```

### 4. 添加 `ResetFocus()` 函数

添加 `ResetFocus()` 函数：

```
public void ResetFocus () {
    theEventSystem.SetSelectedGameObject(newFocus);
}
```

提示 你可以通过 `if(theEventSystem.currentSelectedGameObject == null)` 来检查焦点是否丢失。

### 5. 保存并分配引用

保存脚本，然后在 `GameHUD` 中，将 `EventSystem` 赋值给 `Event System` 参数，并将 `Pause toggle` 赋值给 `New Focus` 参数。

### 6. 测试取消功能

点击 Play 进行测试，在香蕉可移动模式下按下游戏手柄上的 B（取消）按钮，测试取消功能。指针消失，焦点设置到 `Pause toggle` 上，玩家可以继续游戏。与此功能密切相关的是能够关闭焦点。在可移动模式下这样做，可以防止玩家在移动香蕉皮的过程中“取消暂停”游戏。

### 7. 在 `GameHUD` 中创建 `RemoveFocus` 函数

回到 `GameHUD`，创建另一个用于移除焦点的函数：

```
public void RemoveFocus () {
    theEventSystem.SetSelectedGameObject(null);
}
```

你需要在按下 `Wheelbarrows` 按钮时立即调用此函数，但前提是存在活跃的游戏手柄。

### 8. 在 `CustomPointer` 脚本中添加 `GameHUD` 变量

在 `CustomPointer` 脚本中，为 `GameHUD` 脚本添加一个变量：

```
public GameHUD gameHUD;
```

### 9. 在 `ActivatePointer` 脚本中调用 `RemoveFocus`

在 `ActivatePointer` 脚本的底部，检查到活跃的游戏手柄之后，调用 `RemoveFocus` 函数：

```
gameHUD.RemoveFocus();
```

### 10. 保存并分配引用

保存所有脚本，并将 `HUD Manager` 对象赋值给 `Pointer` 的 `Game HUD` 参数。

### 11. 最终测试

点击 Play 并进行测试。

在可移动模式下，玩家在按下取消按钮之前无法再导航 GUI。这也修复了问题，使得香蕉皮能够在按下按钮时被可靠地拾取。

下一个功能是当玩家用完最后一个 `Wheelbarrows` 时关闭指针。为此，你需要在 `Wheelbarrow` 计数更新时设置一个标志，然后在玩家放下当前香蕉皮时关闭指针。

1.  在 `PlayerMovable` 脚本中，添加以下变量：

    ```
    bool empty = false; // 如果没有更多 Wheelbarrows，用于关闭指针的标志
    ```

2.  在 `TouchPhase.Began` 部分，将 `if (persistent.wheelbarrows == 0)` 这一行改为以下内容：

    ```
    if (persistent.wheelbarrows == 0){
    barrowToggle.interactable = false; // 禁用 toggle
    empty = true;
    }
    ```

3.  在 `TouchPhase.Ended` 部分，添加以下内容：

    ```
    if (empty) pointer.GetComponent().ResetPointer();
    ```

4.  点击 Play 并使用所有 `Wheelbarrows` 进行测试。当最后一个香蕉皮被放下时，指针消失。下一个测试是看看你是否可以取消然后返回使用剩余的 `Wheelbarrows`。

5.  点击 Play，移动一个香蕉皮，按下取消按钮，然后返回并重试。一旦你重新进入可移动模式，指针就会变得可见。让我们在玩家取消该模式时，重置 `PlayerMovable` 脚本中的 `usingGamepad` 标志。

6.  在 `PlayerMovable` 脚本的 `StopMovable` 函数底部，添加以下内容：

    ```
    usingGamepad = false;
    ```

7.  因为它会最后一次通过 `Update` 函数，将 `if(Input.GetButtonUp("Submit"))` 条件判断改为以下内容：

    ```
    if(Input.GetButtonUp("Submit")) {
    HandleTouch(10, pointerPosition, TouchPhase.Ended);
    if(empty) return;
    pointer.GetComponent().SetPointerState (1); // 开启常规指针
    }
    ```

8.  保存脚本并再次测试。

这次，过程进行得很顺利。在使用鼠标检查之前，你需要过滤掉在轴未被使用时打开指针的情况。点击 `Wheelbarrow` toggle 会调用 `CustomPointer` 脚本中的 `ActivatePointer` 函数。让我们在其中添加检查：

1.  向 `CustomPointer` 脚本再添加一个变量：

    ```
    public PlayerMovable playerMovable;
    ```

2.  在 `ActivatePointer` 函数的顶部，将 `if(!usingGamepad)` 这一行改为：

    ```
    if(!playerMovable.usingGamepad) return;
    ```

3.  保存脚本，并将 HUD Manager 赋值给 Pointer 的 Player Movable 组件的新参数。

4.  点击 Play 并使用鼠标测试香蕉皮移动过程。

5.  再次检查游戏手柄的使用情况。

两种工作流程都按预期运行。

#### 粉碎薄荷糖

处理完香蕉后，是时候考虑消除薄荷糖的威胁了。由于薄荷糖（旋转器）总是在移动，消灭哪一个其实并不重要。最快的解决方案是让玩家点击一个薄荷糖。但他可能花了很多 `tipCoins` 来消灭一个薄荷糖，所以你需要做一些更有趣（更有回报）的事情。

##### 消除旋转器

让我们从基础开始，关闭被拾取的薄荷糖（旋转器）的碰撞器和渲染器。

1.  创建一个新的 C# 脚本并命名为 `Neutralizer`。它需要能够与对应的 UI 对象和 `Persistent` 进行通信。你可以从 `PlayerMovable` 脚本中复制大部分代码，并将 `barrow` 改为 `crusher`。

2.  添加 UI 的命名空间：

    ```
    using UnityEngine.UI;
    ```

3.  添加变量：

    ```
    private Persistent persistent;
    private Text crusherCount;
    private Button crusherButton;
    private AudioSource theAudio;
    public AudioClip crushFX;
    ```

4.  在 `Start` 函数中查找并赋值：

    ```
    persistent = GameObject.Find("Holder").GetComponent<Persistent>();
    crusherCount = GameObject.Find("Count C").GetComponent<Text>();
    crusherButton = GameObject.Find("Crushers").GetComponent<Button>();
    theAudio = GetComponent<AudioSource>();
    ```

5.  添加一个临时的 `OnMouseDown` 函数：

    ```
    void OnMouseDown() {
        NukeIt();
    }
    ```

    这将使测试更加方便。

6.  现在添加完成所有工作的 `NukeIt` 函数：

    ```
    public void NukeIt () {
        if(persistent.candyCrushers == 0 || crusherButton.interactable == false) return; // 没有剩余道具或未激活
        theAudio.PlayOneShot(crushFX);
        // 禁用碰撞器和渲染器
        GetComponent<Collider>().enabled = false;
        GetComponent<Renderer>().enabled = false;
        persistent.candyCrushers--; // 减少道具数量
        crusherCount.text = persistent.candyCrushers.ToString(); // 更新 UI
    }
    ```

7.  保存脚本并将其添加到三个旋转器对象上，如果它们之前被禁用，请重新激活。

8.  将粉碎音效片段加载到它们的 `Crush FX` 参数中。

9.  打开 `GameHUD` 脚本，并在 `Start` 函数中添加以下内容：

    ```
    UpdateCrusher ();
    ```

10. 创建新函数：

    ```
    public void UpdateCrusher () {
        crusherCount.text = persistent.candyCrushers.ToString();
    }
    ```

11. 保存脚本并进行测试。

薄荷糖在被拾取后会从场景中消失，并且计数会减少。你将在后续完善此功能。

##### 雇佣帮手

为了让玩家购买清除那些烦人薄荷糖的手段物有所值，你将引入一个角色来让任务更有趣。来自第 4 章的持武器守卫角色将为游戏增添不少趣味。

1.  从第 4 章或第 11 章资源文件夹导入 `Guard.unitypackage`。

2.  从 3D 资源文件夹中选择守卫，在模型部分，将缩放系数设置为 `0.012`。点击应用。

3.  在骨骼部分，注意守卫被设置为人形。

4.  查看动画部分，了解你在第 4 章中设置的动画片段。

5.  点击每个片段，然后按下预览窗口的播放按钮来观看动画。

6.  创建一个新片段并命名为 `Guard Quick Block`。

7.  将其起始帧设置为 218，结束帧设置为 222。

注意 `Guard Run` 和 `Guard Walk` 动画与 `Guard WIP` 之间的区别。WIP 代表原地行走。使用 Mecanim，你可以利用烘焙到根动画中的变换来移动角色，或者通过脚本控制移动。如果动画包含根运动，也可以选择不使用它。在这种情况下，你将让动画来移动角色。

对于这个小游戏来说，设置完整的 Mecanim 控制并不值得花费时间，因此你将直接从脚本调用动画，并仅使用少数 Mecanim 功能。你首先需要为状态机创建一个动画控制器：

1.  在项目视图的 Mecanim 文件夹中创建一个新的动画控制器。

2.  将其命名为 `Guard Animator Controller`。

## 初始设置

3.  将守卫拖入场景视图，使其位于倾斜板的顶部中央区域（图 11-5），并将其旋转 180 度，使其面朝前方。

![A323847_1_En_11_Fig5_HTML.jpg](img/A323847_1_En_11_Fig5_HTML.jpg)

图 11-5. 位于板子顶部中央的守卫

4.  从组件菜单或添加组件按钮的物理子菜单中，为守卫添加一个角色控制器组件。角色控制器是一个碰撞器和物理对象的结合体，仅遵循基本的物理规则，并附带一些对角色有用的额外参数。这是一种快速设置非常简单角色的好方法，但实际上并不使用刚体物理，因此有一定局限性。

5.  在角色控制器组件中，如果默认值不是以下数值，请将（碰撞器）中心 Y 设置为 1.4，半径设置为 0.5，高度设置为 2.75。

6.  通过将守卫动画控制器直接拖放到层级视图中的守卫身上，将其添加到角色上。你会看到它自动进入动画器组件的控制器字段。

7.  将守卫拖入板子组，这样当板子倾斜时，他会随之移动。

8.  从 3D 资源文件夹中展开守卫资源，直到你能看到动画片段（图 11-6）。

![A323847_1_En_11_Fig6_HTML.jpg](img/A323847_1_En_11_Fig6_HTML.jpg)

图 11-6. 展开后的守卫资源

9.  在层级视图中选择守卫，然后点击动画器选项卡；如果该选项卡不可见，请从窗口菜单中打开它。

10. 现在将 `Guard Idle`、`Guard Narrow Idle`、`Guard Run`、`Guard Walk` 和 `Guard Quick Block`（拖入两次）动画片段拖入动画器窗口。第一个拖入的片段被设置为默认状态（显示为橙色）。在最初的测试中，你希望他从奔跑状态开始。

1.  右键点击“守卫奔跑”状态，选择“设为图层默认状态”。

2.  保存场景并播放。守卫会跑到棋盘的另一侧。你将使用几个过渡来利用快速阻挡块。

3.  右键点击“守卫快速阻挡”状态，选择“创建过渡”。

4.  将连接线拖放到“守卫奔跑”上。

5.  右键点击“守卫快速阻挡 0”状态，选择“创建过渡”。

6.  将连接线拖放到“守卫行走”上（图 11-7）。

![A323847_1_En_11_Fig7_HTML.jpg](img/A323847_1_En_11_Fig7_HTML.jpg)

图 11-7. 包含两个“守卫快速阻挡”过渡的守卫动画剪辑/状态

默认过渡使用第一个剪辑的结束时间作为条件，混合到下一个状态。你将触发第一个状态，它会自动混合到第二个状态，并在那里开始循环播放。

## 动画与脚本配置

你将使用“注视”功能让守卫指向目标薄荷糖的方向。由于它们不断移动，守卫走向哪一个都无所谓，因此你将创建一个数组来存放薄荷糖，并设置守卫按顺序追击它们。

1.  创建一个新的 C# 脚本，命名为 `Crusher`。

2.  添加以下变量：

```csharp
    public Transform[] targets; // 薄荷糖
    internal int maxCrushers = 3; // 每局游戏的最大粉碎者数量
    int currentTarget = 0; // 当前目标的索引号
    Transform target; // 当前目标的位置
    ```

3.  在 `Start` 函数中，将目标初始化为数组的第一个元素：

```csharp
    target = targets[0]; // 设置第一个目标
    ```

4.  在 `Update` 函数中，添加以下代码：

```csharp
    transform.LookAt(target);
    ```

当守卫与目标相交时，需要通过薄荷糖的 `Neutralizer` 脚本更新 GUI，并分配下一个目标。

5.  创建 `OnTriggerEnter` 函数：

```csharp
    void OnTriggerEnter (Collider collider) {
    if (collider.transform == target){
    collider.GetComponent<Neutralizer>().NukeIt();
    GetNextTarget();
    }
    }
    ```

6.  以及获取下一个目标的函数：

```csharp
    void GetNextTarget() {
    currentTarget ++;
    if (currentTarget < maxCrushers) {
    target = targets[currentTarget];
    }
    }
    ```

7.  保存脚本并将其添加到守卫身上。

8.  将 `Targets` 数组大小设置为 3，并将三个 `Spinner` 拖入插槽。

9.  保存场景。

10. 点击“播放”，观看守卫清理薄荷糖。当任务完成时，守卫会疯狂旋转并在棋盘上弹跳。

## 基点与状态控制

接下来，守卫需要一个返回的基点，以及一种告知他任务完成的方式。

1.  对于基点，创建一个空的游戏对象，并为其添加一个球体碰撞器。

2.  将碰撞器设置为“触发器”。

3.  将其命名为“守卫基点”，并添加到棋盘组中。

4.  在场景视图中，将其移动到守卫的脚部。它将始终是最后一个目标，因此你可以将其添加到守卫的目标数组中。

5.  将目标数组大小设置为 4，并将“守卫基点”作为元素 3 添加进去。

6.  在 `Crusher` 脚本中，创建以下变量：

```csharp
    internal bool hunting = true;
    Animator animator;
    ```

`hunting` 标志允许你在 `Update` 函数中开启或关闭 `LookAt`。`finished` 标志将在循环再次开始前停止 `LookAt`。动画器让你能够与状态引擎通信以更改动画。一旦任务完成，你还需要禁用“粉碎者”按钮。

7.  在 `Start` 函数中，分配动画器：

```csharp
    animator = GetComponent<Animator>();
    ```

8.  在 `Update` 函数中使用 `hunting` 标志：

```csharp
    void Update () {
    if (hunting) {
    transform.LookAt(target);
    }
    }
    ```

9.  在 `OnTriggerEnter` 函数的顶部，添加以下代码：

```csharp
    if(!hunting) return;
    ```

10. 在 `<Neutralizer>().NukeIt()` 这一行上方，添加以下代码：

```csharp
    animator.CrossFade("Guard Quick Block",0.1f);
    ```

11. 在 `GetNextTarget` 函数中，添加一个 `else`：

```csharp
    else {
    currentTarget = 3;
    target = targets[currentTarget];
    animator.CrossFade("Guard Quick Block 0",0.1f);
    }
    ```

12. 保存并测试。现在，当他摧毁薄荷糖后，会平静地走回基点并旋转，因为代码在尝试中和非薄荷糖对象时会抛出错误。再加一个条件即可避免该问题。

13. 在 `OntriggerEnter` 函数中，紧接在 `if (!hunting)` 行下方，添加以下代码：

```csharp
    if (collider.transform == target && currentTarget == 3) {
    hunting = false;
    animator.CrossFade("Guard Narrow Idle",.5f);
    return;
    }
    ```

14. 保存并测试。

## 速度与朝向调整

如果他完成任务后需要走很长一段路才能回到基点，你可能会觉得他的行走速度慢得令人痛苦。这可以在动画器视图中修复：

1.  选中守卫。

2.  在动画器选项卡中，选中守卫行走状态。

3.  在检视面板中，将速度设置为 3。

4.  顺便将奔跑速度改为 1.25。

现在，如果他在到达基点后能转身就好了。你将让他转身面向棋盘中心（球落下的地方）。注意过渡到空闲状态的 `CrossFade` 时间为 0.75 秒。

1.  创建一个新变量：

```csharp
    public Transform theBoard;  // 棋盘中心
    ```

2.  在 `CrossFade("Guard Narrow Idle` 行下方，添加以下代码：

```csharp
    transform.LookAt(theBoard);
    ```

3.  保存脚本，并将棋盘对象分配给新参数。

4.  保存场景并测试。

现在守卫开始表现得相当不错了。

## 连接奖励系统

你可能已经注意到，粉碎机的数量一直在减少，但在场景开始时尚未初始化。现在是时候将守卫连接到奖励系统的其余部分了。

1.  在动画器视图中，将守卫窄空闲状态设置为默认状态。

### 粉碎机脚本与商店制作

2. 在粉碎机脚本中，将 `hunting` 变量的值设置为 `false`。玩家可能想用也可能不想用他的粉碎机，所以守卫不应被激活，直到玩家按下粉碎机按钮。这意味着你还需要访问 UI。

3. 在粉碎机脚本顶部，添加以下代码：
```csharp
using UnityEngine.UI;
```
并且你需要联系持久化脚本来查看已购买了多少粉碎机。

4. 添加以下变量：
```csharp
Persistent persistent;
Button crusherButton;
```

5. 在 `Start` 函数中找到它们：
```csharp
persistent = GameObject.FindWithTag("Holder").GetComponent();
crusherButton = GameObject.Find("Crushers").GetComponent();
```

6. 创建将从按钮按下时调用的函数：
```csharp
public void Activate() {
    // 获取最大可用粉碎机数量
    maxCrushers = persistent.candyCrushers;
    if (maxCrushers > 3) maxCrushers = 3;
    if (maxCrushers == 0) return;
    hunting = true;
    animator.CrossFade("Guard Run",.2f);
}
```
激活时，粉碎机数量会从持久化脚本更新。数量上限为 3，即场景中薄荷糖的最大数量。如果没有可用数量，则忽略激活。

7. 保存脚本。

8. 选中粉碎机（UI 按钮）。在其按钮组件中，使用守卫对象和激活函数添加一个点击事件。你可以在守卫完成任务后禁用该按钮，并在狩猎激活后阻止重复激活，这样玩家在守卫完成前就无法再次按下它。

9. 在 `GetNextTarget` 的 `else` 子句底部，添加以下代码：
```csharp
crusherButton.interactable = false;
```

10. 在 `Activate` 函数顶部，添加以下代码：
```csharp
if (hunting) return;
```

11. 在持久化脚本中，将粉碎机数量设置为 2。测试，然后将数量设置为 5，以确保从场景中移除正确数量的薄荷糖，并且正确数量的粉碎机在下一场游戏中持续存在。

由于守卫流程只是一次性操作，游戏手柄的添加将很简单。GUI 导航已经就绪，因此唯一任务是在按下粉碎机开关时，将焦点重置到暂停开关上。

1. 打开粉碎机脚本。

2. 为 `GameHUD` 添加一个变量：
```csharp
public GameHUD gameHUD;
```

3. 在 `Activate` 函数中，紧接在 `if(hunting) return` 行下方，添加以下代码：
```csharp
gameHUD.ResetFocus();
```

4. 保存脚本，并将 HUD 管理器分配给守卫的粉碎机组件的新的 `GameHUD` 参数。

5. 点击播放并使用游戏手柄测试。

### 隐藏守卫

守卫工作正常，但除非玩家花费了一些小费币购买粉碎机，否则守卫不应该出现在棋盘上。为了进一步增加购买的吸引力，你可以从第 4 章引入守卫小屋资源，这样他就有更好的地方待着了。如果这纯粹是一个桌面应用程序，你可以将守卫和守卫小屋放入一个空的游戏对象中，并同时停用它们。然而，Unity 建议关闭网格渲染器和碰撞器，作为临时让对象进出场景的更高效方法。与守卫相关的对象包括守卫小屋、守卫、棍棒和盾牌的渲染器。对于碰撞器，守卫有一个，守卫小屋有两个。

1. 从第 4 章或第 11 章资源文件夹导入 `GuardHouse.package`。

2. 将其预制件（已包含碰撞器）拖入场景，并放置在棋盘左上角，将其 Y 轴旋转设置为 130。

3. 在层级视图中，将其拖入棋盘组。

4. 守卫有点太宽，无法顺利通过门，因此将他稍微移到门前。

5. 同时将守卫基点对象移到那里。

6. 点击播放并测试。你可能会注意到，弹珠在进入角落时可能会强行挤到守卫下方。

7. 确保守卫离结构足够远，以便能再次滚出来。

你可以从粉碎机脚本控制可见性和碰撞器。

1. 向粉碎机脚本添加以下变量：
```csharp
//用于切换开/关
public Renderer guardHouse;
public Renderer guard;
public Renderer club;
public Renderer Shield;
public CharacterController guardCollider;
public Collider gHWallLeft;
public Collider gHWallRight;
```

2. 创建以下函数来执行操作：
```csharp
void ToggleGuardStuff(bool state) {
    crusherButton.interactable = state;
    guardHouse.enabled = state;
    guard.enabled = state;
    club.enabled = state;
    Shield.enabled = state;
    guardCollider.enabled = state;
    gHWallLeft.enabled = state;
    gHWallRight.enabled = state;
}
```

3. 在 `Start` 函数底部，根据粉碎机数量切换守卫对象的开或关：
```csharp
if(persistent.candyCrushers > 0) ToggleGuardStuff(true);
else ToggleGuardStuff(false);
```

4. 保存脚本并分配新对象，确保为渲染器对象使用守卫网格对象（图 11-8）。

![A323847_1_En_11_Fig8_HTML.jpg](img/A323847_1_En_11_Fig8_HTML.jpg)

图 11-8. 新参数分配 注意，你可以展开守卫对象以更轻松地定位子对象。

5. 点击播放并通过用完粉碎机并开始另一场游戏来测试功能。守卫（和守卫小屋）仅在玩家购买了至少一个粉碎机时出现。

### 制作商店

奖励系统已经就绪，现在该制作商店了。玩家将在这里花费他的小费币、购买更多金币，以及购买能让他更轻松获胜的功能。如果商店是一个独立的关卡或场景，并且你在游戏过程中允许玩家访问它，那么你就必须存储棋盘关卡中几乎所有物体的变换信息，这样当他返回时场景才能保持一致。如果你用第二个 Canvas 来遮挡棋盘关卡场景，那么当场景其余部分运行时，这个 Canvas 就可以包含你的商店。这种方案的缺点是，玩家可能想在点击“开始游戏”按钮之前先查看商店。对于第一种方案，一个简单的替代方法是，只允许玩家从主菜单或开始界面访问商店。这样做还有一个额外的好处，那就是让玩家在判断路径是容易还是困难之前，更有可能购买辅助服务。

1. 创建一个新场景，并将其保存为 `Store Level`。

2. 选择摄像机，将其清除标志设置为纯色，并删除方向光（如果默认存在的话）。

3. 将窗口大小设置为 16 × 9 或你预设的某个尺寸。

4. 从第 11 章的资源文件夹中导入 `Store.unitypackage`。

5. 在 2D 视口模式下，如果蓝色矩形角点尚未与锚点和画布边界对齐，请将其拖拽对齐。GUI 已经为你设置好，但尚未连接到游戏（图 11-9）。Canvas 设置为“随屏幕大小缩放”、“匹配宽度或高度”，并使用诺基亚 Lumia 的尺寸作为参考分辨率，居中于宽度和高度之间。中心面板锚定在中心，标题锚定在顶部，价格面板锚定在底部。两个导航按钮锚定在各自的角落。请随意在你预设的尺寸下检查屏幕显示效果。

![A323847_1_En_11_Fig9_HTML.jpg](img/A323847_1_En_11_Fig9_HTML.jpg)

图 11-9. 商店预制体 在连接任何功能之前，我们先将其添加到构建设置中，以便从开始菜单访问。

6. 保存场景，然后选择编辑 ➤ 构建设置 ➤ 添加打开的场景。

7. 关闭构建设置。

8. 将 `Check for DDLs` 预制体添加到场景中，并保存场景。

要激活手柄功能，你当然需要提供一个“首次选中的”GUI 对象。为了鼓励玩家花钱，这个对象将是“购买金币”按钮。

1. 从游戏对象菜单 ➤ UI 子菜单中，添加一个事件系统对象。

2. 将“购买金币”对象拖拽到“首次选中”字段中。

3. 点击“播放”按钮，使用手柄测试商店功能。

4. 保存场景。

开始菜单已在第 10 章中为手柄导航设置好了，因此在连接好功能后，你现在应该可以正常使用手柄了。

## 完成开始菜单

为了访问商店关卡，你将更新开始菜单并完成其功能。

1.  打开开始菜单。
2.  导入`StartGUIextras.unitypackage`。
3.  将游戏视图设置为 16:9 比例。
4.  将`Start GUI Extras`预制体直接拖拽到场景的`Canvas`中。
5.  如果蓝色矩形角点尚未与锚点和画布边界对齐，请将其拖拽对齐。
6.  检查你预设的各种屏幕尺寸，确保元素保持良好的位置和缩放比例。这些额外元素包括商店、制作人员名单和附加内容按钮，以及一些简单的说明（图 11-10）。

![A323847_1_En_11_Fig10_HTML.jpg](img/A323847_1_En_11_Fig10_HTML.jpg)

图 11-10. 开始菜单的新增内容

7.  导入`CanvasCredits.unitypackage`。
8.  将`Canvas Credits`预制体拖拽到层级视图中。
9.  将其拖拽到层级视图中，而不是现有的`Canvas`中（图 11-11）。

![A323847_1_En_11_Fig11_HTML.jpg](img/A323847_1_En_11_Fig11_HTML.jpg)

图 11-11. 制作人员名单 Canvas——每个人都应获得荣誉！

`Canvas Credits`是场景中的第二个`Canvas`对象。与常规游戏对象一样，激活和停用 GUI Canvas 会消耗电量，因此你将再次隐藏图形并禁用拾取以节省资源。使用第二个 Canvas 可以让你同时处理其所有组件，但也有一些注意事项。

1.  点击“播放”。新的 Canvas 会出现在第一个 Canvas 内容的后面。在层级视图中更改`Canvas Credits`的位置无法解决此问题。解决方法是更改排序顺序。
2.  在其`Canvas`组件中，将排序顺序设置为 1（图 11-12），然后点击“播放”。

![A323847_1_En_11_Fig12_HTML.jpg](img/A323847_1_En_11_Fig12_HTML.jpg)

图 11-12. 调整排序顺序——数字越小越先绘制

这次它保持在最上层。提示 你可以通过先关闭再打开`Canvas`组件，在编辑模式下将 Canvas 前置以便于操作。

3.  将鼠标悬停在“退出”或“制作人员名单”按钮上。按钮会响应，但这是不应该的，因此你需要一种方法来在显示制作人员名单时阻止与主 Canvas 的交互。最简单的方法是用一个全尺寸的面板对象将其覆盖。
4.  退出播放模式，从游戏对象菜单中选择 UI ➤ 面板，向`Canvas Credits`组添加一个面板，如果它没有自动缩放，则将其缩放至全尺寸。
5.  在播放模式下，再次尝试悬停按钮。这次按钮没有响应。
6.  停止播放模式，将阻挡面板移动到 Canvas 的顶部，这样它就不会阻挡制作人员名单面板的关闭按钮，并将其颜色的 Alpha 值设置为 0。
7.  将`Canvas`组件的排序顺序设置为 1。要隐藏和显示制作人员名单，你将禁用 Canvas。这样做时，制作人员名单的关闭按钮也会被禁用。我们将在`GameManager`脚本中实现这一点。
8.  打开`GameManager`脚本。
9.  添加以下变量：

```
public Canvas creditsCanvas;
public Button closeCredits;
```

10.  保存脚本，并将对象分配给它。
11.  添加以下函数：

```
public void OpenCredits () {
    creditsCanvas.enabled = true;
}
public void CloseCredits () {
    creditsCanvas.enabled = false;
}
```

12.  在`Start`函数中添加对`CloseCredits`的调用，以确保它在启动时处于关闭状态：

```
CloseCredits ();
```

13.  保存脚本，并禁用`Canvas Credits`的`Canvas`组件。

现在，你可以通过按钮的“点击时”事件，将按钮与这些新函数连接起来了。

1.  从主 Canvas 中选择 Credits 按钮，并创建一个 On Click 事件。
2.  将`Game Manager`加载为其对象，并将`Game Manager`的`OpenCredits()`函数分配给它。
3.  从`Canvas Credits`中选择 Close 按钮，并创建一个 On Click 事件。
4.  将`Game Manager`加载为其对象，并将`Game Manager`的`CloseCredits()`函数分配给它。
5.  点击 Play，通过打开和关闭 credits 面板进行测试。

应用程序的 Exit 按钮编码相当简单，但在编辑器中，如果没有特殊的编辑器代码，它实际上无法停止播放。编写几行专用代码是值得的。

1.  在`GameManager`中，添加以下函数：

```
public void EndGame (){
    Application.Quit(); // 结束应用程序
    #if UNITY_EDITOR
    UnityEditor.EditorApplication.isPlaying = false;
    #endif
}
```

对于某些移动平台，你可能无法让游戏自行关闭。这将在第 12 章中讨论。

2.  保存脚本，从主 Canvas 中选择 Exit 按钮；创建一个 On Click 事件。
3.  将`Game Manager`对象加载到其中，并将`GameManager`的`EndGame()`函数分配给它。加载 Store 将很容易。
4.  向`GameManager`脚本添加以下函数：

```
public void LoadStoreLevel () {
    SceneManager.LoadScene("Store Level");
}
```

5.  选择 Store 按钮并创建一个 On Click 事件。
6.  将`Game Manager`对象加载到其中，并将`Game Manager`的`LoadStoreLevel()`函数分配给它。
7.  保存场景并播放以进行测试。

## 连接商店

处理完 Start 菜单的其余功能后，是时候处理商店功能了。你可能已经猜到，商店将与`Persistent`脚本保持联系，所有重要数据都保存在该脚本中。

1.  打开`Store Level`场景。
2.  创建一个新的空游戏对象，并将其命名为`Store Manager`。
3.  创建一个新脚本，并将其命名为`StoreManager`。
4.  将`StoreManager`脚本添加到`Store Manager`对象。
5.  在顶部添加以下路径：

```
using UnityEngine.UI;
using UnityEngine.SceneManagement;
```

6.  添加以下变量：

```
Persistent persistent;
//GUI
public Text CurrentCoins;
public Text CurrentWheelbarrows;
public Text CurrentCandyCrushers;
// 购买价格
private float wbPrice;
private float crusherPrice;
private float coinPrice;
private float coinAmount;
// 价格标签
public Text wbPriceLabel;
public Text crusherPriceLabel;
public Text coinPriceLabel;
public Text coinAmountLabel;
```

7.  在`Start`函数中，确保时间正在运行：

```
Time.timeScale = 1;
```

你在`Board Level`中添加了在退出时重置时间的代码，但为了确保你的 yield 语句能够正确执行，在此场景中也重置时间是最安全的。

8.  查找并分配`Holder`对象：

```
persistent = GameObject.Find("Holder").GetComponent<Persistent>();
```

9.  然后获取购买价格（以防它们已被更改）：

# 商店管理系统实现

## 价格与文本初始化

在 `StoreManager` 脚本的 `Start` 函数中，首先从 `Persistent` 脚本加载价格数据。

```csharp
//更新价格
wbPrice = persistent.wbPrice;
crusherPrice = persistent.crusherPrice;
coinPrice = persistent.coinPrice;
coinAmount = persistent.coinAmount;
```

`Store Level` 加载时文本已经设置好，但通过使用变量来表示数量，如果你想要更改数量，可以更新文本。

1.  在此之下，更新 GUI 中的定价：

```csharp
//加载到价格标签
wbPriceLabel.text = wbPrice.ToString() + " each";
crusherPriceLabel.text = crusherPrice.ToString() + " each";
coinPriceLabel.text = coinAmount.ToString() + " for $" + coinPrice.ToString();
```

2.  保存脚本，并在 `Price Panel` 对象中分配相应的文本组件（图 11-13）。

![A323847_1_En_11_Fig13_HTML.jpg](img/A323847_1_En_11_Fig13_HTML.jpg)

图 11-13. `Store Manager` 的分配

## 场景导航函数

3.  添加返回主菜单（即 `Start Menu`）的函数：

```csharp
public void LoadStartMenu () {
    // 前往主菜单
    SceneManager.LoadScene("Start Menu");
}
```

4.  创建用于运行游戏的函数：

```csharp
public void LoadBoardLevel () {
    // 运行游戏
    SceneManager.LoadScene("Board Level");
}
```

5.  保存脚本。

6.  为 `Play` 和 `Main Menu` 按钮创建新的 `On Click` 事件，并将新的 `StoreManager` 函数 `LoadBoardLevel()` 和 `LoadStartMenu()` 分配给它。

## 更新当前资源显示

一旦场景加载并找到 `Persistent` 脚本，你将希望更新当前的总数。与 `GameHUD` 中一样，你将从中获取它们，并直接加载到 GUI 文本中。

1.  添加以下函数：

```csharp
public void UpdateTipCash () {
    CurrentCoins.text = persistent.cash.ToString();
}
public void UpdateBarrow () {
    CurrentWheelbarrows.text = persistent.wheelbarrows.ToString();
}
public void UpdateCrusher () {
    CurrentCandyCrushers.text = persistent.candyCrushers.ToString();
}
```

2.  在 `Start` 函数的底部调用它们：

```csharp
// 获取当前值并在 UI 中更新它们
UpdateTipCash ();
UpdateBarrow ();
UpdateCrusher ();
```

3.  保存脚本。

4.  将相应的文本对象分配给 `Store Manager` 组件的参数。

5.  保存场景，并从 `Start Menu` 场景开始播放。

6.  在此过程中测试菜单和 `Play` 按钮。

## 购买功能实现

对于购买按钮，会涉及一些简单的数学计算。在这个阶段，你将神奇地通过点击按钮获得 `tipCoins`。你可能需要一条消息来告知交易是否完成。

1.  重新加载商店关卡。

2.  在 `StoreManager` 脚本中，添加以下函数来购买 `tipCoins`：

```csharp
public void BuyCoins () {
    // 在此处执行实际购买...
    // 添加金币
    persistent.cash += coinAmount;
    // 更新 UI
    UpdateTipCash ();
    TransactionComplete();
}
```

对于两个游戏内购，你需要处理资金不足的情况。你可能还希望在交易完成时提供一个提示。在添加交易函数之前，不必费心保存脚本。

3.  对于 `Wheelbarrow` 的购买，添加以下代码：

```csharp
public void BuyWheelbarrow () {
    // 检查资金是否充足
    if(persistent.cash < wbPrice) {
        InsufficientFunds();
        return;
    }
    // 添加金币
    persistent.wheelbarrows += 1;
    // 扣除金钱
    persistent.cash -= wbPrice;
    // 更新 UI
    UpdateBarrow ();
    UpdateTipCash ();
    TransactionComplete();
}
```

4.  对于 `crusher` 的购买，添加以下代码：

```csharp
public void BuyCrusher () {
    // 检查资金是否充足
    if(persistent.cash < crusherPrice) {
        InsufficientFunds();
        return;
    }
    // 添加金币
    persistent.candyCrushers += 1;
    // 扣除金钱
    persistent.cash -= crusherPrice;
    // 更新 UI
    UpdateCrusher ();
    UpdateTipCash ();
    TransactionComplete();
}
```

## 交易消息与音效

这里添加一两个音效会很合适。消息部分用一点文字就能实现，但它需要先出现然后消失。在 `Credits` 面板中，你需要管理多个 UI 元素，因此创建了另一个 `Canvas`。交易消息非常简单，包含一个 `Image` 和一个 `Text`，所以你将通过在 `Canvas` 内上下移动它们来隐藏和显示。作为额外的好处，这些图像还能阻止玩家快速多次点击。让我们看看它们的效果。

1.  将 `Transaction Complete` 对象拖到 `Canvas` 底部。它会出现（如图 11-14 所示），你可以看到它将如何遮挡商店按钮。

![A323847_1_En_11_Fig14_HTML.jpg](img/A323847_1_En_11_Fig14_HTML.jpg)

图 11-14. 交易消息阻止了进一步购买的操作

2.  检查你的各种屏幕预设，确保商店按钮始终被遮挡。

3.  将 `Transaction Complete` 对象拖回顶部，然后将 `Insufficient Funds` 对象拖到底部，查看其效果。然后再将其拖回顶部。

4.  在 `Store Manager` 中，为两个 `Image` 创建变量：

```csharp
//交易消息
public Image insufficientFunds;
public Image transactionComplete;
```

5.  保存脚本。

如果你使用 `PlayOneShot`，可以只用一个 `Audio Source` 组件。

1.  为 `Store Manager` 添加一个 `Audio Source` 组件。

2.  在 `StoreManager` 脚本中添加一个变量，以便快速引用：

```csharp
AudioSource theAudio;
```

3.  添加几个音效：

```csharp
public AudioClip buzzer;
public AudioClip dinger;
```

4.  在 `Start` 函数中分配 `Audio Source`：

```csharp
theAudio= GetComponent();
```

要在短暂暂停后关闭和打开图像，你将使用 `IEnumerator` 和 `yield`。传递给协程的参数告诉它要显示哪个图像以及显示多长时间。

5.  在 `StoreManager` 的闭合花括号上方添加以下代码：

```csharp
IEnumerator TurnOffMessage (Image currentSibling,float pause) {
    yield return new WaitForSeconds(pause);
    currentSibling.transform.SetAsFirstSibling();
}
```

6.  添加以下函数：

```
void InsufficientFunds() {
    insufficientFunds.transform.SetAsLastSibling();
    theAudio.PlayOneShot(buzzer);
    StartCoroutine(TurnOffMessage(insufficientFunds, 0.5f));
}
void TransactionComplete () {
    transactionComplete.transform.SetAsLastSibling();
    theAudio.PlayOneShot(dinger);
    StartCoroutine(TurnOffMessage(transactionComplete, 0.2f));
}
```

你可以根据自己的喜好调整时间。

7.  保存脚本。

8.  将音效 `BuzzerSoft` 和 `Ding`，以及两个交易对象加载到新参数中。

9.  将 [添加 On Click 事件] 连接到 `Buy Coins`、`Buy Wheelbarrows` 和 `Buy Candy Crushers` 按钮，并分别关联到 `Store Manager` 的 `BuyCoins()`、`BuyWheelbarrow()` 和 `BuyCrusher()` 函数。

10. 将相应的 UI 元素分配给 `Store Manager` 的 `Insufficient Funds` 和 `Transaction Complete` 参数。

11. 在 `Persistent` 脚本中将 `Wheelbarrows` 和 `CandyCrushes` 设置为 0。

12. 运行并测试商店功能。

`tipCoins` 的实际购买过程将在第 12 章中介绍，但你的小游戏现在看起来已经相当不错了。

## 总结

在本章中，你增强了游戏的功能，为变现创造了更好的环境。为了支持“商店”及其数据，你充分利用了 `Persistent` 脚本，使得各种物品和金币能够在不同关卡或场景切换时得以保留和访问。除了游戏内货币 `tipCoins`，你还允许玩家购买重新排列香蕉皮的能力，并在第 4 章角色的帮助下，消灭薄荷糖。所有新功能都通过增强的 GUI 菜单和元素整合在一起。

对于香蕉皮，你引入了允许玩家在棋盘上手动拖拽香蕉皮对象的功能。考虑到移动平台上常见的触摸功能，代码被设计为同时支持触摸和鼠标操作。在为两种输入方案设计时，你了解到鼠标点击的触摸计数始终返回零。为了实现完整的三种操作方式，你通过生成自己的指针对象添加了手柄功能，为手柄用户提供了一种可视化的方式来选择和移动香蕉皮。

通过使用 `Time.timeScale`，你学会了如何在不影响 UI 交互的情况下暂停游戏。这为你提供了一种方法，防止玩家在弹珠重置期间浪费时间，使重新排列香蕉皮在视觉上更容易，并让你的游戏能够处理移动设备上常见的打断情况。

使用守卫角色来摧毁入侵的薄荷糖，让你有机会进一步了解 `Mecanim`，以及如何通过脚本控制状态。更重要的是，守卫碾碎薄荷糖的行为提供了大量的视觉享受，让玩家觉得他们的购买物有所值。

最后，你学到了一些使用 Unity UI 的新技巧，包括使用多个 Canvas 以及控制兄弟层级顺序，以便按命令显示和隐藏各种 UI 元素，并阻止不必要的交互。