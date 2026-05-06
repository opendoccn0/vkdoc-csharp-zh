# 第 8 章：图形用户界面

### 清单 8-6. `GUILabel.cs`：使用 GUI 框架在屏幕上渲染文本的类

```
01 using UnityEngine;
02 using System.Collections;
03 [ExecuteInEditMode]
04 public class GUILabel : MonoBehaviour
05 {
06 //标签内容
07 public GUIContent LabelData;
09 //标签样式
10 public GUIStyle LabelStyle;
12 //标签矩形区域
13 public Rect LabelRegion;
15 //绘制标签
16 void OnGUI()
17 {
18 Rect FinalRect = new Rect(LabelRegion.x * Screen.width, LabelRegion.y *
Screen.height, LabelRegion.width * Screen.width, LabelRegion.height * Screen.height);
19
20 GUI.Label(FinalRect, LabelData, LabelStyle);
21 }
22 }
```

- **第 07、10 和 13 行。** 添加了公共成员 `LabelData`、`LabelStyle` 和 `LabelRegion`，用于定义标签的内容（它将显示什么）、样式（它将如何显示）以及位置数据（它将出现在屏幕上的位置）。当标签组件添加到对象时，这些属性都可以通过对象检查器进行访问和自定义。
- **第 20 行。** 在 `OnGUI` 事件中调用 `GUI.Label` 函数，以指定的内容、样式和大小将标签文本渲染到屏幕上。

**注意** 有关 `GUI` 类的更多信息，请参阅在线 Unity 文档：[`docs.unity3d.com/Documentation/Components/gui-Basics.html`](http://docs.unity3d.com/Documentation/Components/gui-Basics.html)。

我们需要标签类来显示弹药数量和玩家生命值状态。为此，让我们通过将 `GUILabel` 类拖放到 GUI 对象上，向场景中的根 GUI 对象添加两个标签组件。添加后，通过对象检查器中的*标签数据*、*标签样式*和*标签区域*值配置每个标签（参见图 8-13）。对于标签数据，生命值标签的文本应设置为 *Health*，弹药标签的文本应设置为 *Ammo*。两个标签的文本颜色都应设置为*白色*。对于标签样式对象，字体大小应设置为 *20*。对于标签区域，生命值标签的位置渲染在 `(0.01, 0.01)`，弹药标签的位置渲染在 `(0.9, 0.01)`。



