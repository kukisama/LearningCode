# 编写测试用例

[返回首页](../../README.md) · 所属分类：[开发技术](.)

---

## xUnit 基础

### Fact - 无参数测试

```csharp
using Xunit;

public class BookEntityTests
{
    [Fact]
    public void NewBook_ShouldHaveDefaultValues()
    {
        var book = new BookEntity();
        Assert.NotNull(book);
        Assert.Equal(0, book.ChapterCount);
    }
}
```

### Theory - 参数化测试

```csharp
public class UrlResolverTests
{
    [Theory]
    [InlineData("https://example.com", "/path", "https://example.com/path")]
    [InlineData("https://a.com/dir/", "page.html", "https://a.com/dir/page.html")]
    [InlineData("https://b.com", "https://c.com/x", "https://c.com/x")]
    public void ResolveUrl_ShouldCombineCorrectly(
        string baseUrl, string relative, string expected)
    {
        var result = UrlResolver.Resolve(baseUrl, relative);
        Assert.Equal(expected, result);
    }
}
```

---

## 常用断言

```csharp
Assert.Equal(expected, actual);
Assert.NotNull(obj);
Assert.True(condition);
Assert.Contains("keyword", text);
Assert.Empty(list);
Assert.Single(list);
Assert.Throws<ArgumentNullException>(() => Method(null));
await Assert.ThrowsAsync<OperationCanceledException>(
    () => AsyncMethod(cancelledToken));
Assert.IsType<SqliteBookRepository>(service);
```

---

## 测试异步代码

```csharp
[Fact]
public async Task SearchAsync_WithValidKeyword_ReturnsResults()
{
    var useCase = CreateSearchUseCase();
    var cts = new CancellationTokenSource();

    var results = await useCase.SearchAsync("测试", cts.Token);

    Assert.NotEmpty(results);
    Assert.All(results, r => Assert.NotEmpty(r.BookName));
}

[Fact]
public async Task SearchAsync_WhenCancelled_ThrowsOperationCancelled()
{
    var useCase = CreateSearchUseCase();
    var cts = new CancellationTokenSource();
    cts.Cancel();

    await Assert.ThrowsAsync<OperationCanceledException>(
        () => useCase.SearchAsync("test", cts.Token));
}
```

---

## Arrange-Act-Assert (AAA) 模式

```csharp
[Fact]
public void ChapterStatus_FromPending_CanTransitionToDownloading()
{
    // Arrange
    var chapter = new ChapterEntity { Status = ChapterStatus.Pending };

    // Act
    chapter.Status = ChapterStatus.Downloading;

    // Assert
    Assert.Equal(ChapterStatus.Downloading, chapter.Status);
}
```

---

## 集成测试

```csharp
public class SqliteBookRepositoryTests : IDisposable
{
    private readonly string _dbPath;
    private readonly SqliteBookRepository _repo;

    public SqliteBookRepositoryTests()
    {
        _dbPath = Path.GetTempFileName();
        _repo = new SqliteBookRepository(_dbPath);
    }

    [Fact]
    public async Task SaveAndGet_ShouldReturnSameBook()
    {
        var book = TestHelpers.CreateTestBook();
        await _repo.SaveAsync(book);
        var loaded = await _repo.GetByIdAsync(book.Id);

        Assert.NotNull(loaded);
        Assert.Equal(book.Title, loaded.Title);
    }

    public void Dispose()
    {
        if (File.Exists(_dbPath)) File.Delete(_dbPath);
    }
}
```

---

## 测试最佳实践

| 实践 | 说明 |
|------|------|
| 每个测试独立 | 不依赖其他测试的执行顺序 |
| 快速执行 | 单元测试应在毫秒级完成 |
| 有意义的命名 | 测试名表达意图 |
| 单一断言焦点 | 每个测试验证一个行为 |
| 使用 AAA 模式 | Arrange-Act-Assert 结构清晰 |
| 避免测试实现 | 测试行为，不测试内部细节 |

---

## 小结

- xUnit 提供 `[Fact]` 和 `[Theory]` 两种测试方式
- 使用 AAA 模式组织测试代码
- 异步测试使用 `async Task` 返回类型
- 集成测试使用 `IDisposable` 清理资源

---

[返回首页](../../README.md)
