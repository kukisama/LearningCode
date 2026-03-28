# ViewModel 与数据绑定

[返回首页](../../README.md) · 所属分类：[框架知识](.)

---

## 数据绑定概述

数据绑定是 MVVM 模式的核心机制——它将 View（AXAML）中的控件属性与 ViewModel 中的数据属性自动连接起来。

```
┌──────────────┐   Binding    ┌──────────────────┐
│  TextBox     │ ←──────────→ │  ViewModel       │
│  .Text       │   双向同步    │  .SearchKeyword  │
└──────────────┘              └──────────────────┘
```

---

## 绑定模式

| 模式 | 语法 | 说明 |
|------|------|------|
| 单向 | `{Binding Path, Mode=OneWay}` | 数据 → UI（默认） |
| 双向 | `{Binding Path, Mode=TwoWay}` | 数据 ↔ UI |
| 单次 | `{Binding Path, Mode=OneTime}` | 只绑定一次 |
| 单向到源 | `{Binding Path, Mode=OneWayToSource}` | UI → 数据 |

```xml
<TextBox Text="{Binding SearchKeyword, Mode=TwoWay}" />
<TextBlock Text="{Binding StatusMessage}" />
<Slider Value="{Binding FontSize}" Minimum="12" Maximum="36" />
```

---

## CommunityToolkit.Mvvm 实战

### 源生成器属性

```csharp
public partial class ReaderViewModel : ObservableObject
{
    [ObservableProperty]
    private string _currentChapterTitle = "";

    [ObservableProperty]
    private double _fontSize = 18.0;

    [ObservableProperty]
    private bool _isLoading;

    // 联动通知
    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(HasPreviousChapter))]
    [NotifyPropertyChangedFor(nameof(HasNextChapter))]
    private int _currentChapterIndex;

    public bool HasPreviousChapter => CurrentChapterIndex > 0;
    public bool HasNextChapter => CurrentChapterIndex < TotalChapters - 1;
}
```

### 命令绑定

```csharp
public partial class SearchViewModel : ObservableObject
{
    [RelayCommand]
    private void ClearResults()
    {
        SearchResults.Clear();
    }

    [RelayCommand]
    private async Task SearchAsync(CancellationToken ct)
    {
        IsSearching = true;
        try
        {
            var results = await _searchUseCase.SearchAsync(SearchKeyword, ct);
            SearchResults.Clear();
            foreach (var r in results)
                SearchResults.Add(r);
        }
        finally
        {
            IsSearching = false;
        }
    }

    [RelayCommand]
    private async Task DownloadBookAsync(SearchResult book)
    {
        await _downloadUseCase.StartDownloadAsync(book);
    }
}
```

对应的 AXAML：

```xml
<Button Content="搜索" Command="{Binding SearchCommand}" />
<Button Content="清空" Command="{Binding ClearResultsCommand}" />
<Button Content="下载" Command="{Binding DownloadBookCommand}"
        CommandParameter="{Binding SelectedResult}" />
```

---

## ObservableCollection 与 UI 同步

```csharp
public ObservableCollection<SearchResult> SearchResults { get; } = new();

SearchResults.Add(result);    // UI 自动显示新项
SearchResults.Remove(result); // UI 自动移除
SearchResults.Clear();        // UI 自动清空
```

> ⚠️ `ObservableCollection` 通知的是集合变化（增删），不是元素属性变化。如果需要元素内部属性变化也通知 UI，元素类型本身也需要实现 `INotifyPropertyChanged`。

---

## 数据转换器（Converters）

```csharp
public class BoolToVisibilityConverter : IValueConverter
{
    public object Convert(object value, Type targetType,
        object parameter, CultureInfo culture)
    {
        return (bool)value ? true : false;
    }

    public object ConvertBack(object value, Type targetType,
        object parameter, CultureInfo culture)
    {
        throw new NotImplementedException();
    }
}
```

> 💡 Avalonia 支持直接在绑定中使用 `!` 反转布尔值：`IsVisible="{Binding !IsLoading}"`

---

## DataContext 设置

```csharp
// 方式 1：在代码中设置
public SearchView()
{
    InitializeComponent();
    DataContext = new SearchViewModel(...);
}

// 方式 2：通过 DI 容器
var viewModel = serviceProvider.GetRequiredService<SearchViewModel>();
searchView.DataContext = viewModel;
```

```xml
<!-- 方式 3：设计时数据（用于 IDE 预览和智能提示） -->
<UserControl x:DataType="vm:SearchViewModel"
             d:DataContext="{x:Static vm:DesignData.SearchViewModel}">
```

---

## 小结

- 数据绑定是 MVVM 的核心，连接 UI 和 ViewModel
- CommunityToolkit.Mvvm 的 `[ObservableProperty]` 和 `[RelayCommand]` 大幅简化代码
- `ObservableCollection<T>` 实现列表自动同步
- 转换器解决类型不匹配问题

---

[返回首页](../../README.md)
