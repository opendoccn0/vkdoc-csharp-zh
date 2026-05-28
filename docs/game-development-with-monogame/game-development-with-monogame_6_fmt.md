# 8. 打包游戏：添加花欢功能

你即将完成你的小型平台游戏。你已经做了很多工作，从覆盖敌人 AI 行为到制作自己的菜单屏幕系统。现在你需要做的是添加一些亮点，让游戏更加精美。让我们为你的游戏添加一些音频和粒子效果引擎。

## 加载音乐和音效

MonoGame 使得添加自己的声音文件变得非常简单。MonoGame 支持三种类型的音频文件：`.wav`、`.mp3` 和 `.ogg`。关于如何使用 MonoGame 的音频类，有一些注意事项。有两个主要的音频类：`SoundEffect` 和 `Song`。`SoundEffect` 加载 `.ogg` 和 `.wav` 文件，而 `Song` 接受 `.mp3` 文件。`SoundEffect` 用于特定情景的实例，例如玩家跳跃或敌人被击中时。`Song` 用于背景音乐和环境音效，例如丛林或夜晚场景。你可以像这样在 `GameRoot` 的 `LoadContent()` 方法中加载音频文件的实例：

```
#region Audio Load
jumpSnd = Content.Load<SoundEffect>("Fx/Jump");
CoinSnd = Content.Load<SoundEffect>("Fx/Coin");
getHit = Content.Load<SoundEffect>("Fx/GetHit");
EnemyHitSound = Content.Load<SoundEffect>("Fx/EnemyHitSound");
AttackSound = Content.Load<SoundEffect>("Fx/AttackSound");
SamuraiSlash = Content.Load<SoundEffect>("Fx/Slash");
main = Content.Load<Song>("Music/Theme");
end = Content.Load<Song>("Music/GameOver");
#endregion
```

播放歌曲也非常简单。在 `GameRoot.cs` 的 `Initialize()` 方法中，你使用 MonoGame 媒体库提供的 `MediaPlayer` 类来播放音乐，如下所示：

```
MediaPlayer.Play(main);
```

音效有自己的播放方法。例如，在 `GameRoot` 的 `Update()` 方法中，这个用于攻击的函数会每 2/3 秒播放一次攻击音效：

```
if (Input.IsPressed(Keys.K) && punchDelay >= 0.65f)
{
    punchDelay = 0;
    AttackSound.Play();
}
if (Input.IsPressed(Keys.K))
{
    AnimState = 3;
}
```

音频方面就是这样。使用条件语句还可以避免音效重复播放，如上面代码所示。你还需要稍微调整碰撞检测，以免重复调用同一个音效：

```
if(player.playerRect.Intersects(redEnemy.topofHead) && player.hasjumped)
{
    // Makes all enemy rect properties 0 to prevent continuous sound calls
    EnemyHitSound.Play();
    redEnemy.mainBody.Height = 0;
    redEnemy.mainBody.Width = 0;
    redEnemy.topofHead.Width = 0;
    redEnemy.topofHead.Height = 0;
    redEnemy.anim = redAnimations[2];
    redEnemy.speed = 0;
}
```

## 制作粒子发射器

作为最后的润色，你需要制作一个粒子引擎。具体做法是：获取一些简单的形状纹理（如星形和菱形），并为它们赋予自己的物理逻辑，从而在玩家移动或跳跃时生成一条快速而华丽的拖尾。

首先，为了便于组织，创建一个单独的文件来存放粒子引擎的相关代码。将该文件命名为 `ParticleEmitter.cs`，并在其中写入两个类：`Particle` 类和 `ParticleEngine` 类。

# 粒子引擎详解

下面来解释这两个类的细节。`Particle` 类代表单个粒子实体，包含纹理、速度变量和颜色。你还有一个 `size` 变量用于改变纹理的大小。每个粒子实体都由 `ParticleEngine` 类管理，该类负责指定粒子的生成位置，并控制进出场景的粒子数量。

`ParticleEngine` 并不直接影响粒子的实际移动速度——速度相关的逻辑只在 `Particle` 类中。你需要在 `GameRoot` 类中更新粒子引擎，使其跟随玩家移动，具体如下：

```csharp
public class GameRoot : Game
{
    ParticleEngine particleEngine;

    Protected override void LoadContent(){
        List<Texture2D> textures = new List<Texture2D>(); // 加载粒子纹理供粒子引擎使用
        textures.Add(Content.Load("Particles/diamond"));
        textures.Add(Content.Load("Particles/star"));
        particleEngine = new ParticleEngine(textures, player.position);
        // 用于绘制和更新粒子引擎的纹理与位置
    }

    protected override void Update (GameTime gameTime){
        particleEngine.EmitterLocation = new Vector2(player.position.X+20, player.position.Y+30);// 将粒子引擎位置更新到玩家位置
        particleEngine.Update();
    }

    Protected override Draw(GameTime gameTime){
        particleEngine.Draw(_spriteBatch);
    }
}
```

现在运行游戏，你会看到发射器位置会随着玩家的移动而移动！图 8-1 展示了运行效果。

![../images/508651_1_En_8_Chapter/508651_1_En_8_Fig1_HTML.png](img/508651_1_En_8_Fig1_HTML.png)

**图 8-1** 跟随玩家背后的粒子引擎

我们来讨论一下粒子引擎的工作原理，以便更容易理解。

### 列表及其作用

这里使用的列表主要是为了优化内存。这个列表会不断地移除和添加你所加载的菱形和星形图像。`ParticleEngine` 类会不断添加和移除每一个生成的粒子实例，从而实现内存优化。无论你向列表中添加多少种纹理，引擎都会从内存中移除每种纹理所对应粒子的每个实例。那么粒子的方向是如何决定的呢？

### 物理效果与粒子数量的摆动

在 `Particle` 类的 `Update()` 方法中，每个粒子的位置 `Vector2` 都会通过速度向量 `Vector2` 主动移动。在私有方法 `NewParticle()` 中，当你给这个速度向量赋值时，粒子拖尾的速度就会受到影响。如果你修改代码的某一部分，根据输入的不同会得到不同的效果。如果输入一个比代码中 -1 更小的负数，粒子会像从玩家身体中飞出一样。如果输入正数，粒子看起来就会像是从玩家背后喷出。

至于每帧产生的粒子数量，如果你调整 `ParticleEngine` 中的 `maxParticles` 整数值，就会得到更多的粒子。

这里有两个挑战，你可能会感兴趣：

- 尝试使用不同的纹理制作类似火焰的粒子效果。

```csharp
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using System;
using System.Collections.Generic;

namespace MiniMan.Content.Objects
{
    public class Particle
    {
        public Texture2D Image { get; set; }
        public Vector2 Pos { get; set; }
        public Vector2 Velocity { get; set; }
        public float Angle { get; set; }
        public float AngularVelocity { get; set; }
        public Color Color { get; set; }
        public float Size { get; set; }
        public int LifeTime { get; set; }

        public Particle(Texture2D image, Vector2 pos, Vector2 velocity,
            float angle, float angularVelocity, Color color, float size, int lifeTime)
        {
            Image = image;
            Pos = pos;
            Velocity = velocity;
            Angle = angle;
            AngularVelocity = angularVelocity;
            Color = color;
            Size = size;
            LifeTime = lifeTime;
        }

        public void Update()
        {
            LifeTime--;
            Pos -= Velocity;
            Angle-= AngularVelocity;
        }

        public void Draw(SpriteBatch sprite)
        {
            Rectangle sourceRec = new Rectangle(0, 0, Image.Width, Image.Height);
            Vector2 origin = new Vector2(Image.Width / 2, Image.Height / 2);
            sprite.Draw(Image, Pos, sourceRec, Color,
                Angle, origin, Size, SpriteEffects.None, 0f);
        }
    }

    public class ParticleEngine
    {
        private Random rand;
        public Vector2 EmitterLoc { get; set; }
        private List<Particle> particles;
        private List<Texture2D> images;

        public ParticleEngine(List<Texture2D> images, Vector2 emitterLoc)
        {
            EmitterLoc =  emitterLoc;
            this.images = images;
            this.particles = new List<Particle>();
            rand = new Random();
        }

        public void Update()
        {
            int maxParticles = 5;
            for (int i = 0; i < maxParticles; i++)
            {
                particles.Add(NewParticle());
            }

            for (int particle = 0; particle < particles.Count; particle++)
            {
                particles[particle].Update();
                if (particles[particle].LifeTime <= 0)
                {
                    particles.RemoveAt(particle);
                    particle--;
                }
            }
        }

        private Particle NewParticle()
        {
            Texture2D texture = images[rand.Next(images.Count)];
            Vector2 emitterLocation = EmitterLoc;
            Vector2 velocity = new Vector2(
                1f * (float)(rand.NextDouble() * 1 + 0.4f),
                1f * (float)(rand.NextDouble() * 1 + 0.4f));
            float angle = 2;
            float angularVelocity = 0.1f * (float)(rand.NextDouble() * 1 - 1);
            Color col = new Color(
                (float)rand.NextDouble(),
                (float)rand.NextDouble(),
                (float)rand.NextDouble());
            float size = (float)rand.NextDouble();
            int LifeTime = 6 + rand.Next(5);
            return new Particle(texture, emitterLocation, velocity, angle, angularVelocity, col, size, LifeTime);
        }

        public void Draw(SpriteBatch sprite)
        {
            for (int index = 0; index < particles.Count; index++)
            {
                particles[index].Draw(sprite);
            }
        }
    }
}
```

- 尝试为 `Particle` 类添加不同的构造函数/方法，以实现可复用的效果。

现在你已经完成了所有内容，接下来我们将游戏打包成一个整洁的小文件，以便从你的电脑中访问。

## 打包游戏

发布游戏非常简单。在 Visual Studio 中只需点击几下即可。如图 8-2 所示，右键单击 `MiniMan` 项目名称。

![../images/508651_1_En_8_Chapter/508651_1_En_8_Fig2_HTML.png](img/508651_1_En_8_Fig2_HTML.png)

**图 8-2** 发布游戏

接着单击“发布”（`Publish`），并按照步骤发布到本地文件夹。你可以将游戏发布到任何位置，但这里我们决定发布到已有的文件夹，如图 8-3 所示。

![../images/508651_1_En_8_Chapter/508651_1_En_8_Fig3_HTML.png](img/508651_1_En_8_Fig3_HTML.png)

**图 8-3** 选择发布位置

点击“发布”后，你应该能看到游戏的 `.exe` 文件，带有常见的 MonoGame 图标。恭喜你，你发布了第一个 MonoGame 游戏！

**注意**  
如果你想更改游戏图标，只需将 `Icon.ico` 文件替换为其他图标即可，但必须保持文件名不变。

![../images/508651_1_En_8_Chapter/508651_1_En_8_Figa_HTML.png](img/508651_1_En_8_Figa_HTML.png)

## 结语

在本书中，你学习了以下内容：

*   管理多语言资源文件
*   将游戏优化到每秒 60 帧
*   摄像机与图层
*   关卡编辑器
*   游戏脚本及其用途
*   敌人 AI 模式
*   游戏手柄与屏幕管理
*   用音频和特效增强游戏

随着你的第一款游戏发布，我们打赌你一定很想知道还能用 MonoGame 做些什么。在下一章中，你将获得更多优秀的资源，展示 MonoGame 的能力，同时还有免费实用的资源帮助你开始制作自己的游戏，例如音频、角色精灵表和 UI 组件。我们还将讨论一些值得关注的库，它们能让你的 MonoGame 开发之旅变得更轻松，比如物理与碰撞检测库，以及窗口渲染组件，帮助你更便捷地打造属于自己的完整游戏引擎。