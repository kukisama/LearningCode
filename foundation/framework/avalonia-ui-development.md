# Avalonia UI 开发

[返回首页](../../README.md) · 所属分类：[框架知识](.)

---

## AXAML 基础

AXAML（Avalonia XAML）是 Avalonia 的标记语言，用于声明式定义 UI 界面。如果你熟悉 WPF 的 XAML，会发现 AXAML 几乎一模一样。

### 基本结构

```xml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:vm="using:MyApp.ViewModels"
             x:Class="MyApp.Views.SearchView"
             x:DataType="vm:SearchViewModel">

    <StackPanel Margin="16">
        <TextBlock Text="搜索" FontSize="24" FontWeight="Bold" />
        <TextBox Text="{Binding SearchKeyword}" Watermark="输入关键词..." />
    </StackPanel>

</UserControl>
```

**关键命名空间**：

| 前缀 | URI | 用途 |
|------|-----|------|
| 默认 | `https://github.com/avaloniaui` | Avalonia 控件 |
| `x` | `http://schemas.microsoft.com/winfx/2006/xaml` | XAML 语言特性 |
| `vm` | `using:MyApp.ViewModels` | 项目 ViewModel 引用 |

---

## 常用布局控件

### StackPanel（堆叠布局）

```xml
<StackPanel Spacing="8">
    <TextBlock Text="第一行" />
    <TextBlock Text="第二行" />
</StackPanel>

<StackPanel Orientation="Horizontal" Spacing="8">
    <Button Content="按钮1" />
    <Button Content="按钮2" />
</StackPanel>
```

### Grid（网格布局）

```xml
<Grid RowDefinitions="Auto,*,Auto" ColumnDefinitions="200,*">
    <TextBlock Grid.Row="0" Grid.Column="0" Text="标签" />
    <TextBox Grid.Row="0" Grid.Column="1" Text="{Binding Value}" />
    <ListBox Grid.Row="1" Grid.ColumnSpan="2" ItemsSource="{Binding Items}" />
    <Button Grid.Row="2" Grid.Column="1" Content="确定" />
</Grid>
```

| 值 | 含义 |
|----|------|
| `Auto` | 根据内容自动确定大小 |
| `*` | 占用剩余空间 |
| `2*` | 占用剩余空间的 2 倍 |
| `200` | 固定 200 像素 |

### DockPanel（停靠布局）

```xml
<DockPanel>
    <Menu DockPanel.Dock="Top">...</Menu>
    <StatusBar DockPanel.Dock="Bottom">...</StatusBar>
    <TreeView DockPanel.Dock="Left" Width="200">...</TreeView>
    <ContentControl Content="{Binding CurrentView}" />
</DockPanel>
```

---

## 常用交互控件

### 按钮

```xml
<Button Content="搜索"
        Command="{Binding SearchCommand}"
        IsEnabled="{Binding !IsSearching}" />
```

### 文本输入

```xml
<TextBox Text="{Binding SearchKeyword}"
         Watermark="请输入关键词"
         AcceptsReturn="False" />
```

### 列表

```xml
<ListBox ItemsSource="{Binding Books}" SelectedItem="{Binding SelectedBook}">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal" Spacing="8">
                <TextBlock Text="{Binding Title}" FontWeight="Bold" />
                <TextBlock Text="{Binding Author}" Opacity="0.6" />
            </StackPanel>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

---

## 样式系统

Avalonia 使用类似 CSS 的选择器语法来定义样式：

```xml
<UserControl.Styles>
    <Style Selector="Button">
        <Setter Property="Margin" Value="4" />
        <Setter Property="Padding" Value="8,4" />
    </Style>

    <Style Selector="Button.primary">
        <Setter Property="Background" Value="#1890ff" />
        <Setter Property="Foreground" Value="White" />
    </Style>

    <Style Selector="Button:pointerover">
        <Setter Property="Opacity" Value="0.8" />
    </Style>
</UserControl.Styles>
```

---

## 资源与资源字典

```xml
<UserControl.Resources>
    <SolidColorBrush x:Key="AccentBrush" Color="#1890ff" />
    <x:Double x:Key="DefaultFontSize">14</x:Double>
</UserControl.Resources>

<TextBlock Foreground="{StaticResource AccentBrush}"
           FontSize="{StaticResource DefaultFontSize}" />
```

---

## 图标方案

在 Android 上使用 PathIcon 替代 Unicode emoji（Skia 不加载系统 emoji 字体）：

```xml
<StreamGeometry x:Key="SearchIcon">M9.5,3A6.5,6.5 0 0,1 16,9.5...</StreamGeometry>

<PathIcon Data="{StaticResource SearchIcon}" Width="24" Height="24" />
```

> ⚠️ 不要在 AXAML 中直接使用 Unicode emoji 字符（如 🔍），在 Android 真机上不会显示。详见 [UI 渲染问题](../troubleshooting/ui-rendering-issues.md)。

---

## 小结

- AXAML 是声明式 UI 定义语言，WPF 开发者上手快
- 常用布局：`StackPanel`、`Grid`、`DockPanel`
- 样式系统使用 CSS 选择器风格
- 图标使用 PathIcon + StreamGeometry，避免 Unicode emoji

---

[返回首页](../../README.md)
