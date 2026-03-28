# 译见 Pro 排障手册

[返回首页](../../README.md) · 所属项目：[译见 Pro](.)

---

本文汇总译见 Pro 开发过程中实际遇到的坑，按类别分组。每条记录包含**错误表现、根因分析、解决方案**，方便快速定位和复用。

更深入的专题分析见同目录下的「经验」系列文档（如 [皇帝类拆分](god-class.md)、[SQLite 迁移](sqlite-migration.md) 等）。

---

## 一、Avalonia UI 渲染与布局

### 1.1 GridSplitter 拖拽后列宽类型变化

**错误表现**：左侧导航面板拖拽 GridSplitter 后，宽度行为异常——有时挤压过窄，有时无法恢复原始宽度。

**根因**：Avalonia 中拖拽 GridSplitter 会将固定宽度列（如 `Width="216"`）变为 `*` 比例类型，之后布局行为与初始状态不同。

**解决方案**：固定宽度列加 `MinWidth` 双重约束：
```xml
<ColumnDefinition Width="216" MinWidth="204"/>  <!-- 左侧导航 -->
<ColumnDefinition Width="Auto"/>                  <!-- GridSplitter -->
<ColumnDefinition Width="*" MinWidth="680"/>      <!-- 右侧内容 -->
```

### 1.2 ObservableCollection 计算属性不触发 UI 刷新

**错误表现**：返回 `List<T>` 的计算属性内容变了，但 UI 不更新。

**根因**：Avalonia 的绑定通过引用相等判断是否需要刷新。如果返回的是同一个 List 引用（即使内容变了），`PropertyChanged` 事件不会触发实际刷新。

**解决方案**：必须 `.ToList()` 创建新引用：
```csharp
public List<Item> FilteredItems => _allItems.Where(x => x.IsActive).ToList();
```

### 1.3 ComboBox SelectedItem 绑定显示空白

**错误表现**：ComboBox 绑定了 `SelectedItem`，但控件显示空白。

**根因**：`SelectedItem` 绑定的对象不在 `ItemsSource` 集合中（引用不相等）。

**解决方案**：确保 `ItemsSource` 先赋值且包含当前选中项的同一引用。

### 1.4 BringIntoView() 对已可见元素无效

**错误表现**：ScrollViewer 里调用 `BringIntoView()` 对已经在视口内的元素无反应。

**根因**：Avalonia 的 `BringIntoView()` 只处理不在视口内的情况。

**解决方案**：改用 `TransformToVisual` 计算位置 + 直接赋 `ScrollViewer.Offset`。

### 1.5 嵌套属性绑定不触发更新

**错误表现**：`{Binding Nested.Property}` 改了值但 UI 不更新。

**根因**：Nested 对象的属性没有发 `PropertyChanged` 事件。

**解决方案**：确保 Nested 对象继承 `ObservableObject`，且属性用 `SetProperty` 赋值。

---

## 二、Markdown 渲染

### 2.1 MathBlock 被当作代码块渲染

**错误表现**：LaTeX 公式（`$$...$$`）显示为普通代码块而不是数学公式。

**根因**：Markdig 中 `MathBlock` 继承自 `CodeBlock`。在 block 类型分发的 switch 语句里，`FencedCodeBlock` 先于 `MathBlock` 匹配。

**解决方案**：switch 中 `MathBlock` 必须放在 `FencedCodeBlock` 前面：
```csharp
case MathBlock mathBlock:        // 先匹配
    RenderMathBlock(mathBlock);
    break;
case FencedCodeBlock codeBlock:  // 后匹配
    RenderCodeBlock(codeBlock);
    break;
```

### 2.2 流式渲染卡顿

**错误表现**：AI 回复逐 token 到达时，UI 显示"一顿一顿"。

**根因**：80ms 节流每次把累积 token 一次性渲染，视觉上不流畅。

**解决方案**：改为字符级队列 + 60fps DispatcherTimer 逐字追加，实现打字机效果。每次新流式会话前必须 `Reset()` Animator。

---

## 三、SQLite 数据存储

### 3.1 迁移后 Citations 丢失

**错误表现**：从 JSON 迁移到 SQLite 后，部分聊天消息的引用链接丢失。

**根因**：迁移脚本只迁移了主消息，忘了处理嵌套的 Citations 数组。

**解决方案**：迁移脚本逐字段核对源和目标的字段映射，嵌套结构特别容易遗漏。

### 3.2 路径分隔符不一致

**错误表现**：迁移后媒体工作区的参考图显示不出来。

**根因**：旧 JSON 中有些路径用 `/` 有些用 `\`，路径转换逻辑没有统一归一化。

**解决方案**：路径存储在设计阶段就确定规范（相对路径、`/` 分隔），迁移脚本处理所有历史格式变体。

### 3.3 CreatedAt 被覆盖为迁移时间

**错误表现**：迁移后所有会话的创建时间变成迁移执行时间。

**根因**：INSERT 语句用了 `datetime('now')` 默认值，迁移时没显式传入旧时间戳。

**解决方案**：时间戳字段在迁移时永远显式赋值。

### 3.4 Enum.Parse 空值崩溃

**错误表现**：打开某些旧媒体工作区时崩溃。

**根因**：历史数据中 `CanvasMode` 字段为 null，`Enum.Parse(null)` 抛异常。

**解决方案**：从数据库读历史数据时，对可能缺失的字段必须有默认值兜底。

---

## 四、音频与语音

### 4.1 回环+麦克风混合模式回音

**错误表现**：同时采集系统声音和麦克风时，扬声器外放的声音被麦克风再次采集。

**根因**：同一信号以不同路径、不同延迟重复进入混音。混音后无法区分原始信号与回音。

**解决方案**：短期靠 UI 引导用户选择合适模式；中期做分轨录制保留原始轨道。详见 [音频回音与双轨录制](audio-echo-dual-track.md)。

### 4.2 Azure Speech 连接超时

**错误表现**：语音识别偶发连接超时，尤其在网络波动时。

**根因**：Azure Speech SDK 的连接超时默认值较短，且未配置自动重连策略。

**解决方案**：配置 `SpeechConfig.SetProperty` 调整超时参数，在 `SpeechTranslationService` 中实现断线重连逻辑。

---

## 五、终结点与 API

### 5.1 图片编辑路由不走 deployment

**错误表现**：图片编辑请求始终 404。

**根因**：图片编辑 URL 解析只检查 `EditPrimaryUrl`、`Fallbacks.ImageEdit`、`Image.EditUrlCandidates`，不走 `/deployments/{deployment}/images/...` 路由（图片生成走 deployment 路由）。

**解决方案**：在 Profile 中显式配置图片编辑 URL，不依赖 deployment 路由推导。

### 5.2 APIM "碰巧能用"的配置陷阱

**错误表现**：APIM 配置在某个环境能用，换个环境就不行。

**根因**：APIM 外层（API/Product/Global 级别）有正确配置，operation 级隐式继承了。换环境后继承链不同。

**解决方案**：配置要显式，不依赖隐式继承。能用不代表配对了。

---

## 六、构建与部署

### 6.1 进程占用导致构建失败

**错误表现**：`dotnet build` 报告输出文件被占用。

**根因**：TrueFluentPro.exe 或 Updater.exe 正在运行。

**解决方案**：
```powershell
Get-Process TrueFluentPro, Updater -ErrorAction SilentlyContinue | Stop-Process -Force
dotnet build
```

### 6.2 Updater 构建失败不阻断主构建

**错误表现**：Updater csproj 编译错误时主程序构建也失败。

**根因**：主 csproj 的 `AfterTargets="Build"` 调用了 Updater 编译。

**解决方案**：确保 Updater 编译问题单独修复，不影响主程序的开发调试循环。

---

[返回首页](../../README.md) · 上一篇：[设计决策](design-decisions.md) · 下一篇：[皇帝类拆分](god-class.md)
