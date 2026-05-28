# 第 11 章 ■ 案例研究 1：系统浏览器

**463**

## 绑定器

`Binder` 负责将顶层对象连接在一起。在 `SystemBrowser` 中，除了一个例外情况，所有连接都是固定的：即由 `NavigatorFolders` 发出的 `Progress` 信号，用于更新启动画面上的进度条。初始化完成后，该信号不再使用，因此 `Binder` 会移除其连接。所有其他连接在系统的整个生命周期内保持不变。清单 11-5 和清单 11-6 展示了 `Binder` 的 C# 和 VB .NET 实现。

**清单 11-5.** `Binder` 的 C# 实现

```csharp
public class Binder
{
    private Builder builder;

    // 该处理程序仅在启动期间使用
    // 用于在启动画面上显示进度
    NavigatorFolders.ProgressHandler progressUpdater;

    public Binder(Builder theBuilder)
    {
        builder = theBuilder;
        progressUpdater =
            new NavigatorFolders.ProgressHandler(builder.formSplash.UpdateProgress);
    }

    public void Bind()
    {
        builder.formMenuToolBar.OnViewFolders +=
            new FormMenuToolBar.UniversalHandler(builder.formMain.ShowFolders);
        builder.formMenuToolBar.OnViewFolders +=
            new FormMenuToolBar.UniversalHandler(builder.userSettings.ShowFolders);
        builder.formMenuToolBar.OnViewSearch +=
            new FormMenuToolBar.UniversalHandler(builder.formMain.ShowSearch);
        builder.formMenuToolBar.OnViewSearch +=
            new FormMenuToolBar.UniversalHandler(builder.userSettings.ShowSearch);
        builder.formMenuToolBar.OnViewIcons +=
            new FormMenuToolBar.UniversalHandler(builder.contentFolders.ShowIcons);
        builder.formMenuToolBar.OnViewIcons +=
            new FormMenuToolBar.UniversalHandler(builder.contentSearch.ShowIcons);
        builder.formMenuToolBar.OnViewDetails +=
            new FormMenuToolBar.UniversalHandler(builder.contentFolders.ShowDetails);
        builder.formMenuToolBar.OnViewDetails +=
            new FormMenuToolBar.UniversalHandler(builder.contentSearch.ShowDetails);
        builder.formMenuToolBar.OnUpSelected +=
            new FormMenuToolBar.UniversalHandler(
                builder.navigatorFolders.SelectParentFolder);
        builder.formMenuToolBar.OnAddressChanged +=
            new FormMenuToolBar.AddressChangedHandler(
                builder.navigatorFolders.SelectFolder);
        builder.navigatorFolders.OnFolderChanged +=
            new NavigatorFolders.FolderChangedHandler(builder.contentFolders.Populate);
        builder.navigatorFolders.OnFolderChanged +=
            new NavigatorFolders.FolderChangedHandler(
                builder.formMenuToolBar.ShowAddress);
        builder.navigatorFolders.OnMessage +=
            new NavigatorFolders.MessageHandler(builder.statusBar.Message);
        builder.contentFolders.OnMessage +=
            new ContentFileList.MessageHandler(builder.statusBar.Message);
        builder.contentFolders.OnFolderDoubleClicked +=
            new ContentFileList.FolderDoubleClickedHandler(
                builder.navigatorFolders.SelectFolder);
        builder.coordinatorSearch.OnSearchRequested +=
            new CoordinatorSearch.SearchRequestedHandler(
                builder.contentSearch.Clear);
        builder.coordinatorSearch.OnSearchStart +=
            new ThreadStart(builder.navigatorSearch.Start);
        builder.coordinatorSearch.OnItemFound +=
            new CoordinatorSearch.ItemFoundHandler(builder.contentSearch.Add);
        builder.coordinatorSearch.OnMessage +=
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**464**

```csharp
            new CoordinatorSearch.MessageHandler(builder.statusBar.Message);
    }
}
```

```csharp
new `CoordinatorSearch.MessageHandler`(builder.statusBar.Message); 
builder.navigatorSearch.OnSearchRequested +=
    new `NavigatorSearch.SearchRequestedHandler`(
        builder.formMenuToolBar.ShowAddress);
builder.navigatorSearch.OnSearchRequested +=
    new `NavigatorSearch.SearchRequestedHandler`(
        builder.coordinatorSearch.StartSearch);
builder.navigatorSearch.OnItemFound +=
    new `NavigatorSearch.ItemFoundHandler`(builder.coordinatorSearch.ItemFound); 
builder.navigatorSearch.OnMessage +=
    new `NavigatorSearch.MessageHandler`(builder.coordinatorSearch.FireMessage); 
builder.contentSearch.OnMessage +=
    new `ContentSearchResults.MessageHandler`(builder.statusBar.Message);
}

public void `BindFormSplash`()
{
    builder.navigatorFolders.OnProgress += progressUpdater;
}

public void `UnbindFormSplash`()
{
    builder.navigatorFolders.OnProgress = progressUpdater;
}
```

[`www.it-ebooks.info`](http://www.it-ebooks.info/)