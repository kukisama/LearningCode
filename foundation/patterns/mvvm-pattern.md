# MVVM 模式实践

[返回首页](../../README.md) · 所属分类：[架构模式](.)

---

## 什么是 MVVM

MVVM（Model-View-ViewModel）是 Avalonia / WPF 应用的标准架构模式：

```
┌──────────┐     数据绑定      ┌──────────────┐    调用服务    ┌─────────┐
│   View   │ ←──────────────→ │  ViewModel   │ ───────────→ │  Model  │
│  (AXAML) │   双向绑定        │   (C# 类)    │              │(领域层)  │
└──────────┘                  └──────────────┘              └─────────┘
```

- **Model**：数据和业务逻辑（Domain + Application + Infrastructure）
- **View**：UI 界面（AXAML 文件）
- **ViewModel**：View 和 Model 之间的桥梁

---

## CommunityToolkit.Mvvm

`CommunityToolkit.Mvvm` 是微软官方 MVVM 工具包，通过源生成器大幅简化 ViewModel 的编写。

### 可观察属性

```csharp
public partial class SearchViewModel : ObservableObject
{
    [ObservableProperty]
    private string _searchKeyword = "";

    [ObservableProperty]
    private bool _isSearching;

    // 源生成器自动生成 public 属性 + 变更通知
}
```

### 命令

```csharp
public partial class SearchViewModel : ObservableObject
{
    [RelayCommand]
    private async Task SearchAsync()
    {
        IsSearching = true;
        try
        {
            var results = await _searchUseCase.SearchAsync(SearchKeyword, _cts.Token);
        }
        finally
        {
            IsSearching = false;
        }
    }
    // 源生成器自动生成 SearchCommand 属性
}
```

### 属性变更联动

```csharp
[ObservableProperty]
[NotifyPropertyChangedFor(nameof(CanSearch))]
private string _searchKeyword = "";

public bool CanSearch => !string.IsNullOrWhiteSpace(SearchKeyword);
```

---

## ViewModel 的典型结构

```csharp
public partial class BookshelfViewModel : ObservableObject
{
    // 1. 依赖注入的服务
    private readonly IBookshelfUseCase _bookshelf;
    private readonly IBookRepository _repo;

    // 2. 构造函数接收依赖
    public BookshelfViewModel(IBookshelfUseCase bookshelf, IBookRepository repo)
    {
        _bookshelf = bookshelf;
        _repo = repo;
    }

    // 3. 可观察属性
    [ObservableProperty]
    private bool _isLoading;

    // 4. 集合属性
    public ObservableCollection<BookEntity> Books { get; } = new();

    // 5. 命令
    [RelayCommand]
    private async Task LoadBooksAsync()
    {
        IsLoading = true;
        try
        {
            var books = await _bookshelf.GetAllBooksAsync();
            Books.Clear();
            foreach (var book in books) Books.Add(book);
        }
        finally
        {
            IsLoading = false;
        }
    }

    // 6. 计算属性
    public bool HasBooks => Books.Count > 0;
}
```

---

## 数据绑定实战

```xml
<!-- 文本 -->
<TextBox Text="{Binding SearchKeyword}" Watermark="输入书名..." />

<!-- 命令 -->
<Button Content="搜索" Command="{Binding SearchCommand}"
        IsEnabled="{Binding !IsSearching}" />

<!-- 列表 -->
<ListBox ItemsSource="{Binding SearchResults}" SelectedItem="{Binding SelectedResult}">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <StackPanel>
                <TextBlock Text="{Binding BookName}" FontWeight="Bold" />
                <TextBlock Text="{Binding Author}" Opacity="0.6" />
            </StackPanel>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>

<!-- 可见性 -->
<ProgressBar IsVisible="{Binding IsSearching}" IsIndeterminate="True" />
```

---

## 小结

- MVVM 将 UI（View）和逻辑（ViewModel）完全分离
- CommunityToolkit.Mvvm 通过源生成器简化代码量
- `[ObservableProperty]` 自动处理属性通知
- `[RelayCommand]` 自动生成命令绑定
- `ObservableCollection<T>` 实现列表与 UI 的自动同步

> 💡 更多数据绑定细节参见 [ViewModel 与数据绑定](../framework/viewmodel-databinding.md)

---

[返回首页](../../README.md)
