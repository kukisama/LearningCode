# UI 渲染问题

[返回首页](../../README.md) · 所属分类：[故障排查](.)

---

## Emoji 与 Unicode 图标不显示

### 现象
Android 真机上 Unicode emoji 字符（如 🔍 📚）显示为空白或方块。模拟器可能正常。

### 原因
Avalonia 使用 Skia 渲染引擎，在 Android 上不加载系统 emoji 字体。Supplementary Plane Unicode 字符（U+1F000 以上）无法渲染。

### 解决方案

**方案 1：PathIcon + StreamGeometry（推荐）**

```xml
<StreamGeometry x:Key="SearchIcon">
    M9.5,3A6.5,6.5 0 0,1 16,9.5C16,...
</StreamGeometry>
<PathIcon Data="{StaticResource SearchIcon}" Width="24" Height="24" />
```

**方案 2：捆绑图标字体**

```xml
<FontFamily x:Key="MdiFont">
    avares://MyApp/Assets/Fonts/materialdesignicons.ttf#Material Design Icons
</FontFamily>
<TextBlock FontFamily="{StaticResource MdiFont}" Text="&#xF0349;" />
```

推荐 PathIcon，因为矢量可缩放、不依赖字体加载、跨平台一致。

---

## 字体渲染问题

### 现象
中文字符显示为方块或使用了错误字体。

### 解决
```xml
<!-- 设置字体回退链 -->
<TextBlock FontFamily="Microsoft YaHei, SimHei, WenQuanYi Micro Hei, sans-serif" />

<!-- Android 系统中文字体 -->
<TextBlock FontFamily="Noto Sans CJK SC, sans-serif" />
```

---

## 主题与样式问题

### 排查方法

1. 确认主题配置正确
2. 检查样式优先级：局部样式 > 全局样式 > 主题默认
3. 使用 Avalonia DevTools（F12）检查实际样式值

### 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 按钮颜色不对 | 样式被覆盖 | 检查选择器优先级 |
| 边距异常 | Margin/Padding 冲突 | DevTools 检查 |
| 暗色模式不可见 | 未处理暗色主题 | 使用 DynamicResource |

---

## 布局渲染问题

### 排查方法

1. 添加调试边框：
   ```xml
   <Border BorderBrush="Red" BorderThickness="1">
       <YourControl />
   </Border>
   ```
2. 检查 `HorizontalAlignment` / `VerticalAlignment`
3. 确认 Grid 的 `RowDefinitions` 和 `ColumnDefinitions`

---

## 1px 细线问题（Android 状态栏区域）

在 edge-to-edge 模式下，状态栏区域可能出现 1px 亮线。这是 **Avalonia Insets 层 + Android Window/Theme 层**双重叠加造成的。

### 修复策略

1. **Avalonia 层**：`DisplayEdgeToEdgePreference=true` + `AutoSafeAreaPadding=false` + `SystemBarColor` 与正文背景一致
2. **Android 层**：`decorFitsSystemWindows(false)` + `statusBarColor` 与正文背景一致 + 关闭 `StatusBarContrastEnforced`
3. **Theme 层**：显式设置 `windowLightStatusBar`、`statusBarColor` 等

---

## 小结

- Avalonia + Skia 在 Android 上不渲染系统 emoji
- 使用 PathIcon 或捆绑图标字体替代
- 中文字体通过回退链确保可用
- 使用 Avalonia DevTools（F12）调试样式问题
- 1px 细线需要 Avalonia 层和 Android 层同时修复

---

[返回首页](../../README.md)
