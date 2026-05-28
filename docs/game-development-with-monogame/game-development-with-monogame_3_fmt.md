# 5. 脚本

## 什么是脚本？

众所周知，游戏逻辑不会自己凭空产生。所有游戏都使用某种编程语言来使其运行。大多数游戏引擎和框架使用多种语言，如 Python、Java 和 C++。在 MonoGame 中，C# 是用于编写游戏行为与功能的脚本语言。C# 是一种多才多艺的语言，兼容多个 .NET 库，语法简单易懂，是简单编程的首选语言，让你拥有充分的自由度来编写自己的逻辑。

在本节中，你将从头开始制作一个游戏。你将使用一系列工具来为玩家对象添加动画、移动、重力/交互功能，以及音效。你还将探索第三方库和软件，以扩展你的选择范围，并使开发过程更加轻松。

## 精灵动画与声音

如果游戏中的角色只是一些方块，背景只有单色且没有声音，那将会非常枯燥。游戏世界通常充满了迷人的角色、鲜艳的色彩，以及丰富多彩的奇妙振动。

你将在本书中制作一个小型平台游戏，其中包含以下内容：

*   玩家控制

*   摄像机脚本

*   用户界面和菜单

*   脚本编写（碰撞检测、玩家交互）

*   敌人人工智能

*   一场头目战

你将制作自己的精灵动画播放器，并使用由 GitHub 用户 Thom Bakker 制作的 `InputManager`（[`https://github.com/A1rPun/MonoGame.InputManager`](https://github.com/A1rPun/MonoGame.InputManager)）。

你还将使用 MonoGame 自带的 `Rectangle` 结构体，并编写自己的 `Circle` 结构体来处理碰撞，同时使用 `SoundEffects` 和 `Song` 类来处理音频，并使用 `SpriteEffects` 类作为精灵动画的辅助工具。

**注意** 并非所有精灵表单都拥有相同的宽高比以使所有动画能够适配 `SpriteAnimation` 类。如果精灵存在较多变化，我们建议将多个精灵分割成项目中的连环图条，并尽可能保持每个图条的宽度和高度相同，以实现更流畅的动画效果。

在管线工具中加载内容，如图 5-1 所示。

![../images/508651_1_En_5_Chapter/508651_1_En_5_Fig1_HTML.png](img/508651_1_En_5_Fig1_HTML.png)

图 5-1 MonoGame 管线工具中的所有内容

然后你将使用自己的 `SpriteAnimation` 类，如下所示：

```csharp
public class SpriteManager
{
    protected Texture2D Texture;
    public Vector2 Position = Vector2.Zero;
    public Color Color = Color.White;
    public Vector2 Origin;
    public float Rotation = 0f;
    public float Scale = 1f;
    public SpriteEffects SpriteEffect;
    protected Rectangle[] Rectangles;
    protected int FrameIndex = 0;

    public SpriteManager(Texture2D Texture, int frames)
    {
        this.Texture = Texture;
        int width = Texture.Width / frames;
        Rectangles = new Rectangle[frames];
        for (int i = 0; i < frames; i++)
        {
            Rectangles[i] = new Rectangle(i * width, 0, width, Texture.Height);
        }
    }

    public void Update(GameTime gameTime)
    {
        timeElapsed += (float)gameTime.ElapsedGameTime.TotalSeconds;
        if (timeElapsed > timeToUpdate)
        {
            timeElapsed -= timeToUpdate;
            if (FrameIndex < Rectangles.Length - 1)
                FrameIndex++;
            else if (IsLooping)
                FrameIndex = 0;
        }
    }

    public void setFrame(int frame)
    {
        FrameIndex = frame;
    }
}
```

这个类的作用是像连环图一样逐个分割你的图像。然后它会循环遍历图像的每个切片，以便在游戏时间内渲染它，如图 5-2 所示。

![../images/508651_1_En_5_Chapter/508651_1_En_5_Fig2_HTML.jpg](img/508651_1_En_5_Fig2_HTML.jpg)

图 5-2 分割每个图像

图 5-2 是一个精灵条带，它将通过你的 `SpriteAnimation` 类被分割成三个独立的实例。动画的每一帧都按照图像的宽度进行分割。

在提供的解决方案中，你在 `Game` 根类的 `LoadContent()` 方法中加载玩家的所有动画。你的玩家类总共有五个动画，因此我们将它们放入一个数组中，以便通过一些简单的逻辑在不同动画之间切换。

以下是你将用来操作 `player` 类的变量：

```csharp
/// <summary>
///  Player Sprites and Animation Field
/// </summary>
int AnimState;
private Texture2D idle, Jump, run, Damaged, punch, Fist;
public SpriteAnimation anim;
public SpriteAnimation[] animations = new SpriteAnimation[5];
```

接下来，你实际加载并初始化动画，并将默认动画设置为“idle”。

```csharp
idle = Content.Load("Characters/Player/PlayerIdle");
run = Content.Load("Characters/Player/PlayerRun");
punch = Content.Load("Characters/Player/PlayerPunch");
Fist = Content.Load("Characters/Player/PlayerFist");
Jump = Content.Load("Characters/Player/PlayerJump");
Damaged = Content.Load("Characters/Player/PlayerDamaged");

animations[0] = new SpriteAnimation(idle, 4, 8);
animations[1] = new SpriteAnimation(run, 3, 8);
animations[2] = new SpriteAnimation(Jump, 2, 1);
animations[3] = new SpriteAnimation(punch, 4, 8);
animations[4] = new SpriteAnimation(Damaged, 1, 1);

// Sets the default animation to Idle
player.anim = animations[0];
```

目前在 `GameRoot` 场景中，你有一个正在移动的玩家角色。你还添加了一些与地形的基本碰撞和动画状态，并使用了精灵效果 `Flip` 方法来翻转精灵。如果现在运行游戏，你将拥有一个受重力影响的玩家角色，能够向左、向右、跳跃、出拳并与地形发生碰撞。

```csharp
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;
using Chapter6Game.Content;
using System.Diagnostics;
using MonoGame.Extended;
using Chapter6Game.Content.Objects;
using MonoGame.Extended.ViewportAdapters;

public class GameRoot : Game
{
    OrthographicCamera camera;
    InputManager Input;
    public Vector2 CameraPos;
    Player player = new Player();
    Terrain terrain = new Terrain();
    public Rectangle[] groundRectangles;
    bool flip = false;
    private GraphicsDeviceManager _graphics;
    private SpriteBatch _spriteBatch;
    private Texture2D background { get; set; }

    /// <summary>
    /// 玩家精灵与动画字段
    /// </summary>
    int AnimState;
    private Texture2D idle, Jump, run, Damaged, punch, Fist;
    public SpriteAnimation anim;
    public SpriteAnimation[] animations = new SpriteAnimation[5];
    public Effect effect;

    public GameRoot()
    {
        Input = new InputManager(this);
        _graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        IsMouseVisible = true;
    }

    protected override void Initialize()
    {
        this.Components.Add(Input);
        var viewportAdapter = new BoxingViewportAdapter(Window, GraphicsDevice, 360, 360);
        camera = new OrthographicCamera(viewportAdapter);
        _graphics.PreferredBackBufferWidth = 800;
        _graphics.PreferredBackBufferHeight = 800;
        _graphics.ApplyChanges();
        player.Initialize();
        terrain.Initialize();
        CameraPos = player.position -= new Vector2(-35, 50);
        base.Initialize();
    }

    protected override void LoadContent()
    {
        _spriteBatch = new SpriteBatch(GraphicsDevice);
        idle = Content.Load<Texture2D>("Characters/Player/PlayerIdle");
        run = Content.Load<Texture2D>("Characters/Player/PlayerRun");
        punch = Content.Load<Texture2D>("Characters/Player/PlayerPunch");
        Fist = Content.Load<Texture2D>("Characters/Player/PlayerFist");
        Jump = Content.Load<Texture2D>("Characters/Player/PlayerJump");
        Damaged = Content.Load<Texture2D>("Characters/Player/PlayerDamaged");
        animations[0] = new SpriteAnimation(idle, 4, 8);
        animations[1] = new SpriteAnimation(run, 3, 8);
        animations[2] = new SpriteAnimation(Jump, 2, 1);
        animations[3] = new SpriteAnimation(punch, 4, 8);
        animations[4] = new SpriteAnimation(Damaged, 1, 1);
        // 将默认动画设置为 Idle
        player.anim = animations[0];
        background = Content.Load<Texture2D>("Terrain/Sky");
        terrain.LoadContent(Content);
        effect = Content.Load<Effect>("PixelShader");
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed || Keyboard.GetState().IsKeyDown(Keys.Escape))
            Exit();

        Input.Update(gameTime);
        camera.LookAt(CameraPos);

        if (Input.IsPressed(Keys.W) && !player.hasjumped)
        {
            player.anim = animations[2];
            Debug.WriteLine(AnimState);
            player.position.Y -= 10;
            player.gravity = -5f;
            player.hasjumped = true;
        }
        else
        {
            AnimState = 0;
        }

        if (Input.IsPressed(Keys.K))
        {
            AnimState = 3;
        }
        else
        {
            AnimState = 0;
            player.anim = animations[0];
        }

        if (Input.IsPressed(Keys.A) && !player.isCollidingside)
        {
            flip = true;
            AnimState = 1;
            player.position.X -= player.speed;
            CameraPos.X -= player.speed;
        }
        else
        {
            player.anim = animations[0];
        }

        if (Input.IsPressed(Keys.D) && !player.isCollidingside)
        {
            flip = false;
            CameraPos.X += player.speed;
            player.position.X = player.position.X + player.speed;
            AnimState = 1;
        }

        AnimStates();
        player.Update(gameTime);
        base.Update(gameTime);
    }

    public void AnimStates()
    {
        switch (AnimState)
        {
            case 1:
                AnimState = 1;
                player.anim = animations[1];
                break;
            case 2:
                AnimState = 2;
                player.anim = animations[2];
                break;
            case 3:
                AnimState = 3;
                player.anim = animations[3];
                break;
        }
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.CornflowerBlue);
        var transFormMatrix = camera.GetViewMatrix();
        _spriteBatch.Begin(SpriteSortMode.Immediate, BlendState.AlphaBlend, transformMatrix: transFormMatrix);
        effect.CurrentTechnique.Passes[0].Apply();
        _spriteBatch.Draw(background, new Vector2(-471, 50), Color.White);
        _spriteBatch.Draw(background, new Vector2(0, 50), Color.White);
        _spriteBatch.Draw(background, new Vector2(471, 50), Color.White);
        if (flip)
        {
            player.anim.Draw(_spriteBatch, SpriteEffects.FlipHorizontally);
        }
        else
        {
            player.anim.Draw(_spriteBatch, SpriteEffects.None);
        }
        terrain.Draw(_spriteBatch);
        _spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

![游戏内实现的简单纹理着色器](img/508651_1_En_5_Fig3_HTML.png)

**图 5-3**

游戏中实现的一个简单纹理着色器

如图 5-3 所示，玩家角色精灵以及瓦片/背景的外观与内容管道中看到的效果截然不同。这是因为你正在使用所谓的着色器。

## 什么是着色器？

着色器是一种由图形处理单元（GPU）执行的程序，它操控 GPU 在你的程序中渲染出特定的图形效果。在这个项目中，你为场景中的每个物体添加了一个非常简单的调色板变化，以营造一点复古效果。如果你在游戏根节点的 `Draw()` 方法中注释掉这段代码

```csharp
effect.CurrentTechnique.Passes[0].Apply();
```

游戏就会渲染精灵的原始颜色。

你可以通过将 `Effect` 类加载到管道中来实现这一点。`PixelShader.fx` 文件的内容如下。

```hlsl
#if OPENGL
#define SV_POSITION POSITION
#define VS_SHADERMODEL vs_3_0
#define PS_SHADERMODEL ps_3_0
#else
#define VS_SHADERMODEL vs_4_0_level_9_1
#define PS_SHADERMODEL ps_4_0_level_9_1
#endif

Texture2D SpriteTexture;
sampler s0;

sampler2D SpriteTextureSampler = sampler_state
{
    Texture = <SpriteTexture>;
};

struct VertexShaderOutput
{
    float4 Position : SV_POSITION;
    float4 Color : COLOR0;
    float2 TextureCoordinates : TEXCOORD0;
};

float4 MainPS(VertexShaderOutput input) : COLOR0
{
    float4 color = tex2D(s0, input.TextureCoordinates);
    color.r = color.r * 255;
    color.g = color.g;
    color.b = color.b / 2;
    return color;
}

technique SpriteDrawing
{
    pass P0
    {
        PixelShader = compile PS_SHADERMODEL MainPS();
    }
};
```

MonoGame 使用高级着色语言（HLSL）将着色器渲染到场景中。你可以通过打开内容管道工具，新建一个项，然后点击 `效果` 来创建着色器。

这里真正需要关注的是 HLSL 中的 `float4 MainPS(VertexShaderOutput input)` 方法。你传入一个 `float4` 来表示颜色，并通过 `tex2D` 结构体将其传递，这会影响到 MonoGame 中所有的 `Texture2D`。颜色变量分别代表计算机中的红色（`color.r`）、绿色（`color.g`）和蓝色（`color.b`）。你可以在 0–255（RGB 颜色的范围）的尺度上调整这些值，从而为精灵打造一个漂亮的着色器。我们建议你多尝试这些值，找到适合你游戏的理想效果。请注意，尽管着色器与粒子使用相同的 `.fx` 文件，但它们的处理方式完全不同（后面会详细介绍粒子）。而且，由于着色器在 GPU 处理之前就已经渲染，因此无法在它们已经被渲染到屏幕上之后再对其进行操作。

现在，我们来讨论一些更实际的应用，比如暂停游戏以及在游戏中加入硬币等可收集物品。

## 暂停游戏

暂停游戏很简单。将所有每帧更新都涉及的对象（例如玩家角色、敌人、投射物和可收集物品）放入一个布尔暂停标志中，然后在 `Update()` 方法中像这样用该标志包裹它们：

```csharp
bool paused = false;
if (!paused)
{
    camera.LookAt(CameraPos);
}
Input.Update(gameTime);
if (Input.IsPressed(Keys.P))
{
    paused = true;
} else if (Input.IsPressed(Keys.O))
{
    paused = false;
}
if (!paused)
{
    AnimStates();
    player.Update(gameTime);
}
```

稍后你需要将敌人和可收集物品也纳入暂停函数中。将它们置于暂停布尔标志之下，可以阻止它们在场景中移动。现在，我们先专注于如何通过脚本编写一个新的碰撞结构体来为游戏收集硬币。

## 圆形结构

正如你在 `Player` 和 `Terrain` 类中所见，你正在使用 `Rectangle` 结构来检测碰撞并处理与玩家的碰撞交互。对于能够适配更矩形形状的物体来说，这没问题，但对于更圆形的物品，要正确实现碰撞就有点别扭了。此外，这种方式对于优化游戏以减少内存使用也不够高效。你可以通过创建自己的 `Circle` 结构来解决这个问题。

你的 `Circle` 结构很简单。你以浮点数形式定义圆的半径，并计算每个矩形边之间的距离。如果距离小于圆的半径与矩形边长之和，则说明发生了碰撞。

在 `Circle.cs` 文件中，你可以看到借助 MonoGame 框架中的 `MathHelper` 类，这种计算变得非常简单：

```csharp
using Microsoft.Xna.Framework;
namespace Chapter6Game.Content
{   public struct Circle
{
public Vector2 Center;
public float Radius;
// 用于 Circle 的构造函数
public Circle(Vector2 Position, float radius)
{
Center = Position;
Radius = radius;
}
public bool Intersects(Rectangle rectangle)
{
Vector2 v = new Vector2(MathHelper.Clamp(Center.X, rectangle.Left, rectangle.Right),
MathHelper.Clamp(Center.Y, rectangle.Top, rectangle.Bottom));
Vector2 direction = Center - v;
float distanceSquared = direction.LengthSquared();
return ((distanceSquared >= 0) && (distanceSquared < Radius * Radius));
}
}
}
```

在 `Coins.cs` 文件（即 `Coins` 类所在文件）中，你可以看到在其 `Update` 方法中使用了这个结构：

```csharp
using Chapter6Game.Content.Objects;
using Microsoft.Xna.Framework;
using Chapter6Game;
using Chapter6Game.Content;
using System.Diagnostics;
namespace MiniMan.Content.Objects
{
public class Coins
{
Player player = new Player();
public Vector2 Position;
public Rectangle coinRect;
public SpriteAnimation anim;
public Coins(GameRoot root)
{
Position = new Vector2(-600, 390);
player = root.player;
// coinRect  = new Rectangle((int)Position.X, (int)Position.Y, 32, 32);
}
public void Update (GameTime gameTime)
{
anim.Update(gameTime);
anim.Position = Position;
HandleCollision();
}
public Circle BoundingCircle
{
get
{
return new Circle(Position,  10 );
}
}
public void HandleCollision()
{
if (BoundingCircle.Intersects(player.playerRect))
{
Debug.WriteLine("Circle Collision Found");
}
}
}
}
```

如果你运行程序，可以看到碰撞生效，并且控制台窗口中检测到了圆形碰撞。

现在你需要设置另一个同样重要的事项：一个简单的 UI 来显示生命值。

## 显示生命值

你需要让玩家能够显示生命值，这样当玩家受到伤害时，可以通过三颗心来表示。下面是 `UIHearts.cs` 文件脚本：

```csharp
using Chapter6Game.Content.Objects;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Content;
using Microsoft.Xna.Framework.Graphics;
namespace MiniMan.Content.Objects
{
public  class UIHearts
{
public Player player = new Player();
public Texture2D fullHeart;
public Texture2D emptyHeart;
public Vector2[] Positions = new Vector2[3];
public void LoadContent(ContentManager Content)
{
emptyHeart = Content.Load("UI/EmptyHeart");
fullHeart = Content.Load("UI/Heart");
}
public void Initialize()
{
Positions[0] = new Vector2(-795, 90);
Positions[1] = new Vector2(-820, 90);
Positions[2] = new Vector2(-845, 90);
}
public void Draw(SpriteBatch batch)
{
if (player.health == 3)
{
batch.Draw(fullHeart, Positions[0], Color.White);
batch.Draw(fullHeart, Positions[1], Color.White);
batch.Draw(fullHeart, Positions[2], Color.White);
}
else if (player.health == 2)
{
batch.Draw(fullHeart, Positions[0], Color.White);
batch.Draw(fullHeart, Positions[1], Color.White);
batch.Draw(emptyHeart, Positions[2], Color.White);
}
else if (player.health == 1)
{
batch.Draw(fullHeart, Positions[0], Color.White);
batch.Draw(emptyHeart, Positions[1], Color.White);
batch.Draw(emptyHeart,Positions[2], Color.White);
}
else if (player.health == 0)
{
batch.Draw(emptyHeart, Positions[0], Color.White);
batch.Draw(emptyHeart, Positions[1], Color.White);
batch.Draw(emptyHeart, Positions[2], Color.White);
}
}
}
}
```

现在你需要在 `GameRoot.cs` 中更新心的 `Draw()` 和 `Initialize()` 方法。不要忘记在上面将 `UIHearts` 类声明为一个对象：

```csharp
Public class GameRoot : Game
{
UIHearts hearts = new UIHearts();
...
protected override void Initialize()
{
hearts.Initialize();
}
protected override void Draw(GameTime gameTime)
{
hearts.draw(_spritebatch);
}
}
```

接下来，更新 `InputManager` 中的 `Keys.D` 和 `Keys.A` 语句，让心随玩家移动：

```csharp
if (Input.IsPressed(Keys.A) && !player.isCollidingside)
{
flip = true;
AnimState = 1;
player.position.X -= player.speed;
CameraPos.X -= player.speed;
hearts.Positions[0].X -= player.speed;
hearts.Positions[1].X -= player.speed;
hearts.Positions[2].X -= player.speed;
}
if (Input.IsPressed(Keys.D) && !player.isCollidingside)
{
flip = false;
CameraPos.X += player.speed;
player.position.X = player.position.X + player.speed;
hearts.Positions[0].X += player.speed ;
hearts.Positions[1].X += player.speed;
hearts.Positions[2].X += player.speed ;
AnimState = 1;
}
```

如果你运行游戏，你会看到心会随着玩家移动。现在让我们设置一些简单的调试功能。

## 设置调试

调试是一种有用的工具，用于调整游戏中的微小细节和功能，例如重力、碰撞检测等等。在这种调试方法中，你将使用数字小键盘按键来调整玩家角色的一些小参数，从而让游戏体验更佳。

在脚本中加入一个小的调试方法来进行测试，总比在代码库中来回修改细节要方便。你将使用 C# 的 `System.Diagnostics` 中内置的 `Debug.WriteLine()` 来输出调整值，从而找出最合适的数值。你可以将此方法应用于游戏中的任何内容，从敌人到摄像机的平移和缩放方式，甚至重置游戏。

在 `GameRoot` 类中，创建一个名为 `DebugPlayer()` 的方法，并添加以下代码：

```csharp
public void DebugPlayer(){
if (Input.IsHeld(Keys.NumPad0))
{
player.speed -= 1 ;
Debug.WriteLine("Speed: " + player.speed);
}
if (Input.IsHeld(Keys.NumPad1))
{
player.speed += 1;
Debug.WriteLine("Speed: " + player.speed);
}
if (Input.IsPressed(Keys.NumPad2))
{
player.gravity--;
Debug.WriteLine("Gravity: " + player.gravity);
}
if (Input.IsPressed(Keys.NumPad3))
{
player.gravity++;
Debug.WriteLine( "Gravity:  " + player.gravity);
}
if (Input.IsHeld(Keys.NumPad4))
{
player.playerRect.Width--;
Debug.WriteLine( "Width: " + player.playerRect.Width);
}
if (Input.IsHeld(Keys.NumPad5))
{
player.playerRect.Width++;
Debug.WriteLine("Width: " +  player.playerRect.Width);
}
if (Input.IsHeld(Keys.NumPad6))
{
player.playerRect.Height--;
Debug.WriteLine("Height: " + player.playerRect.Height);
}
if (Input.IsHeld(Keys.NumPad7))
{
player.playerRect.Height++;
Debug.WriteLine("Height: " + player.playerRect.Height);
}
}
```

如果你运行这段代码，可以在 Visual Studio 的控制台输出窗口中看到每个变量的值变化。最好将此方法与实际的 `Update()` 方法分开，以节省 CPU 内存，并且仅在需要时调用。你还可以使用类似的方法绑定到其他按键，测试场景中的其他对象，如敌人和其他物体。

## 小结

在本章中，你学习了脚本的用途、如何利用它让物体之间相互交互，以及可以采取哪些措施来简化开发流程。下一章将介绍敌人 AI 以及如何制作 Boss 战。随后，你将通过添加菜单、音效和粒子效果来继续打磨你的小游戏。

本章的当前游戏版本可在 GitHub 上通过以下链接找到：

[`https://github.com/RamiMorrar/MiniManPart1`](https://github.com/RamiMorrar/MiniManPart1)