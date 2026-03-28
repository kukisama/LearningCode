# 清洁架构详解

[返回首页](../../README.md) · 所属分类：[架构模式](.)

---

## 什么是清洁架构

清洁架构（Clean Architecture）由 Robert C. Martin（Uncle Bob）提出，核心原则是 **依赖方向只能从外向内**。内层不知道外层的存在，外层通过接口与内层通信。

---

## 四层架构

```
┌─────────────────────────────────────────────────┐
│                    UI 层                         │
│         Desktop / Android 平台代码               │
├─────────────────────────────────────────────────┤
│               基础设施层                          │
│         Infrastructure                           │
│   数据库实现    文件操作    网络请求              │
├─────────────────────────────────────────────────┤
│                应用层                             │
│          Application                             │
│   ISearchUseCase    IBookRepository              │
├─────────────────────────────────────────────────┤
│                领域层                             │
│            Domain                                │
│   实体模型    枚举    值对象                      │
└─────────────────────────────────────────────────┘
              ↑ 依赖方向（只能从外到内）
```

---

## 各层职责

### Domain 层（核心）

**原则**：零外部依赖，纯 C# 类。

```csharp
public class BookEntity
{
    public string Id { get; set; }
    public string Title { get; set; }
    public string Author { get; set; }
    public int ChapterCount { get; set; }
    public DateTime CreateTime { get; set; }
}
```

Domain 是最稳定的层，它定义了 "业务是什么"，不应因技术选型变化而改变。

### Application 层（接口）

**原则**：只定义接口，不实现。

```csharp
public interface ISearchBooksUseCase
{
    Task<List<SearchResult>> SearchAsync(string keyword, CancellationToken ct);
}

public interface IBookRepository
{
    Task<BookEntity?> GetByIdAsync(string id);
    Task SaveAsync(BookEntity book);
    Task<List<BookEntity>> GetAllAsync();
}
```

ViewModel 只依赖这些接口，不关心具体实现。这意味着你可以随时替换 SQLite 为其他数据库，ViewModel 完全不需要修改。

### Infrastructure 层（实现）

**原则**：实现 Application 层的接口，处理所有外部交互。

```csharp
public class SqliteBookRepository : IBookRepository
{
    public async Task<BookEntity?> GetByIdAsync(string id)
    {
        using var connection = new SqliteConnection(_connStr);
        // SQLite 查询实现
    }
}
```

所有 "脏活"（网络请求、数据库操作、文件读写）都在这里。

### UI 层（展示）

**原则**：只负责界面展示和用户交互。

```xml
<TextBox Text="{Binding SearchKeyword}" />
<Button Command="{Binding SearchCommand}" Content="搜索" />
<ListBox ItemsSource="{Binding SearchResults}" />
```

---

## 依赖反转原则

```
传统方式（❌ 高层依赖低层）：
  ViewModel → SqliteBookRepository

清洁架构（✅ 都依赖抽象）：
  ViewModel → IBookRepository ← SqliteBookRepository
```

ViewModel 依赖 `IBookRepository`（接口），`SqliteBookRepository` 实现 `IBookRepository`。两者都不直接依赖对方，而是都依赖抽象。

> 💡 依赖注入（DI）正是实现依赖反转的技术手段，参见 [依赖注入](../platform/dependency-injection.md)

---

## 数据流动示例

以搜索功能为例：

```
用户输入关键词 → SearchView (UI)
              → SearchViewModel 调用
              → ISearchBooksUseCase (Application 接口)
              → RuleBasedSearchUseCase (Infrastructure 实现)
              → HTTP 请求 → 解析 HTML
              ← List<SearchResult> 返回数据
              ← 更新 SearchResults → UI 自动更新
```

---

## 清洁架构的好处

| 好处 | 说明 |
|------|------|
| **可测试** | 内层无外部依赖，易于单元测试 |
| **可维护** | 改变实现不影响业务逻辑 |
| **可复用** | Domain/Application 可在其他项目使用 |
| **可扩展** | 新功能通过新接口和实现添加 |

---

## 小结

- 清洁架构采用四层分层：Domain → Application → Infrastructure → UI
- 依赖方向严格从外到内
- 依赖反转通过 DI 容器实现
- 保证代码的可测试性、可维护性和可扩展性

---

[返回首页](../../README.md)
