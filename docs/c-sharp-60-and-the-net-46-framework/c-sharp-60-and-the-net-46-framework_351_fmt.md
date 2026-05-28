# 理解延迟对象实例化

在创建类时，你可能偶尔需要在代码中考虑某个特定的成员变量，而该变量实际上可能永远用不到，因为对象使用者可能不会调用使用它的方法（或属性）。这倒没什么问题。然而，如果该成员变量的实例化需要占用大量内存，这就可能成为问题。

例如，假设你正在编写一个封装数字音乐播放器操作的类。除了预期的方法（如 `Play()`、`Pause()` 和 `Stop()`）之外，你还希望提供返回 `Song` 对象集合（通过名为 `AllTracks` 的类实现）的功能，该集合代表设备上的每一个数字音乐文件。

如果你想跟着做，请创建一个名为 `LazyObjectInstantiation` 的新控制台应用程序项目，并定义以下类类型：

```csharp
// 表示单首歌曲。
class Song
{
  public string Artist { get; set; }
  public string TrackName { get; set; }
  public double TrackLength { get; set; }
}

// 表示播放器上的所有歌曲。
class AllTracks
{
  // 我们的媒体播放器最多可容纳
  // 10,000 首歌曲。
  private Song[] allSongs = new Song[10000];

  public AllTracks()
  {
    // 假设我们在这里填充
    // Song 对象数组。
    Console.WriteLine("正在填充歌曲！");
  }
}

// MediaPlayer 拥有一个 AllTracks 对象。
class MediaPlayer
{
  // 假设这些方法执行一些有用的操作。
  public void Play() { /* 播放一首歌 */ }
  public void Pause() { /* 暂停歌曲 */ }
  public void Stop() { /* 停止播放 */ }
  private AllTracks allSongs = new AllTracks();

  public AllTracks GetAllTracks()
  {
    // 返回所有歌曲。
    return allSongs;
  }
}
```

`MediaPlayer` 的当前实现假设对象使用者会希望通过 `GetAllTracks()` 方法获取歌曲列表。那么，如果对象使用者*不*需要获取这个列表呢？在当前实现中，`AllTracks` 成员变量仍然会被分配，从而在内存中创建 10,000 个 `Song` 对象，如下所示：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 延迟实例化的乐趣 *****\n");

  // 这个调用者不关心获取所有歌曲，
  // 但却间接创建了 10,000 个对象！
  MediaPlayer myPlayer = new MediaPlayer();
  myPlayer.Play();

  Console.ReadLine();
}
```

显然，你宁愿不创建 10,000 个没人会用的对象，因为这会大大增加 .NET 垃圾回收器的负担。虽然你可以手动添加一些代码来确保 `allSongs` 对象仅在需要时才被创建（也许使用工厂方法设计模式），但有一种更简单的方法。

基类库提供了一个有用的泛型类，名为 `Lazy<>`，定义在 `mscorlib.dll` 的 `System` 命名空间中。这个类允许你定义那些*不会*被创建的数据，除非你的代码库实际使用了它。由于这是一个泛型类，你必须指定首次使用时创建的项目类型，可以是 .NET 基类库中的任何类型，也可以是你自己编写的自定义类型。要启用 `AllTracks` 成员变量的延迟实例化，你可以简单地将这段代码：

```csharp
// MediaPlayer 拥有一个 AllTracks 对象。
class MediaPlayer
{
  ...
  private AllTracks allSongs = new AllTracks();

  public AllTracks GetAllTracks()
  {
    // 返回所有歌曲。
    return allSongs;
  }
}
```

替换为：

```csharp
// MediaPlayer 拥有一个 Lazy<AllTracks> 对象。
class MediaPlayer
{
  ...
  private Lazy<AllTracks> allSongs = new Lazy<AllTracks>();
  public AllTracks GetAllTracks()
  {
    // 返回所有歌曲。
    return allSongs.Value;
  }
}
```

除了现在将 `AllTracks` 成员变量表示为 `Lazy<>` 类型之外，请注意之前的 `GetAllTracks()` 方法的实现也已更新。具体来说，你必须使用 `Lazy<>` 类的只读 `Value` 属性来获取实际存储的数据（在本例中，是维护 10,000 个 `Song` 对象的 `AllTracks` 对象）。

通过这个简单的更新，请注意以下更新后的 `Main()` 方法将仅在确实调用 `GetAllTracks()` 时才会间接分配 `Song` 对象：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 延迟实例化的乐趣 *****\n");

  // 这里不会分配 AllTracks 对象！
  MediaPlayer myPlayer = new MediaPlayer();
  myPlayer.Play();

  // 当你调用 GetAllTracks() 时才会分配 AllTracks 对象。
  MediaPlayer yourPlayer = new MediaPlayer();
  AllTracks yourMusic = yourPlayer.GetAllTracks();

  Console.ReadLine();
}
```

![Image](img/image01664.jpeg) `注意` 延迟对象实例化不仅有助于减少不必要对象的分配。如果某个成员具有昂贵的创建代码（例如调用远程方法、与关系数据库通信等），你也可以使用此技术。