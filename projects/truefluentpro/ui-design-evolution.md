# UI 设计演进与布局踩坑

[返回首页](../../README.md) · 所属项目：[译见 Pro](README.md)

---

## 说白了是什么问题

UI 做了好几版大的调整：从"把功能塞进同一个窗口"到"工作台思维"——所有功能模块共享统一的布局骨架。另外左侧面板宽度问题反复折腾了很多次才搞对，是 Avalonia 布局系统的一个典型坑。

---

## "工作台思维"的形成

### 早期：功能堆叠

每切换一个功能就要重新适应布局。顶部工具栏占了 ~120px 纵向空间。看起来像"几个独立软件强行合到一个窗口里"。

### 3.7 版：局部翻新（不够）

技术层面改进了顶部命令区和右侧控件，但本质问题没解决。

### 3.8 版：工作台思维（突破）

核心判断转变：不是"几个功能页放进同一窗口"，而是"一个统一工作台里有几个工作模式"。

```
固定壳层：
├─ 左侧：工作区轨道（72-88px）
├─ 中部：主舞台（62-70%）
├─ 右侧：上下文面板（30-38%）
├─ 底部：可展开任务托盘
└─ GridSplitter：用户可自由调整
```

关键原则：中间永远是主舞台、右侧永远是上下文、导航变成工作区轨道、状态有固定位置。

### 教训

**先定信息架构，再润 UI 皮肤。** 微调样式不如重新定义工作台的信息结构。

---

## 左侧面板宽度问题（Avalonia 布局坑）

### 问题

左侧导航面板宽度在窗口缩放时行为异常。

### 根本原因

Avalonia 的 `ColumnDefinition` 三种模式（固定 / Auto / `*` 比例）在配合 GridSplitter 时行为不直观。拖拽后固定宽度列会变成 `*` 比例类型。

### 最终方案

```xml
<ColumnDefinition Width="216" MinWidth="204"/>  <!-- 固定宽度 + 下限 -->
<ColumnDefinition Width="Auto"/>                  <!-- GridSplitter -->
<ColumnDefinition Width="*" MinWidth="680"/>      <!-- 弹性 + 下限 -->
```

### Avalonia 布局踩坑汇总

| 坑 | 解决 |
|----|------|
| GridSplitter 改变列宽类型 | 固定列设初始值 + MinWidth 双重约束 |
| MinWidth 不约束比例分配 | 关键列用固定宽度而不是 `*` |
| `BringIntoView()` 对已可见元素无效 | 用 `TransformToVisual` + 直接赋 `Offset` |
| ComboBox SelectedItem 绑定空白 | 确保 ItemsSource 包含当前选中项 |
| ObservableCollection 计算属性不刷新 | `.ToList()` 创建新引用 |
| 嵌套属性绑定不触发 | Nested 对象属性要发 `PropertyChanged` |

---

## 设置页面布局演进

模态对话框 → 瀑布流 ScrollSpy → 分区独立 Section。详见 [配置中心演进](config-center-evolution.md)。

---

## 响应式设计

窗口最小尺寸从 `1240×600` 降到 `1000×550`。通过 GridSplitter + MinWidth 确保极窄时内容不重叠。

未来计划用 `AdaptiveTrigger` 自动隐藏侧栏，但目前靠 MinWidth 硬限就够了。

---

[返回首页](../../README.md) · 上一篇：[SQLite 存储迁移](sqlite-migration.md)
