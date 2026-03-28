# SQLite 数据访问

[返回首页](../../README.md) · 所属分类：[开发技术](.)

---

## 为什么选择 SQLite

本地应用需要持久化存储数据时，SQLite 是理想选择：

- **嵌入式**：不需要安装数据库服务器
- **跨平台**：Windows、Linux、macOS、Android 都支持
- **轻量级**：整个数据库就是一个文件
- **性能好**：对于本地应用的数据量绰绰有余

---

## Microsoft.Data.Sqlite

`Microsoft.Data.Sqlite` 是微软官方的轻量级 SQLite ADO.NET 提供程序。

### 基本连接

```csharp
using Microsoft.Data.Sqlite;

using var connection = new SqliteConnection("Data Source=myapp.db");
await connection.OpenAsync();

using var command = connection.CreateCommand();
command.CommandText = "SELECT * FROM books WHERE id = @id";
command.Parameters.AddWithValue("@id", bookId);

using var reader = await command.ExecuteReaderAsync();
while (await reader.ReadAsync())
{
    var title = reader.GetString(reader.GetOrdinal("title"));
    var author = reader.GetString(reader.GetOrdinal("author"));
}
```

> ⚠️ **安全**：始终使用参数化查询（`@id`），防止 SQL 注入攻击。

---

## 仓储模式

### 接口定义（Application 层）

```csharp
public interface IBookRepository
{
    Task<BookEntity?> GetByIdAsync(string id);
    Task<List<BookEntity>> GetAllAsync();
    Task SaveAsync(BookEntity book);
    Task DeleteAsync(string id);
}
```

### 实现（Infrastructure 层）

```csharp
public class SqliteBookRepository : IBookRepository
{
    private readonly string _connectionString;

    public SqliteBookRepository(string dbPath)
    {
        _connectionString = $"Data Source={dbPath}";
        InitializeDatabase();
    }

    private void InitializeDatabase()
    {
        using var conn = new SqliteConnection(_connectionString);
        conn.Open();
        using var cmd = conn.CreateCommand();
        cmd.CommandText = """
            CREATE TABLE IF NOT EXISTS books (
                id TEXT PRIMARY KEY,
                title TEXT NOT NULL,
                author TEXT,
                chapter_count INTEGER DEFAULT 0,
                create_time TEXT,
                update_time TEXT
            );
            """;
        cmd.ExecuteNonQuery();
    }

    public async Task SaveAsync(BookEntity book)
    {
        using var conn = new SqliteConnection(_connectionString);
        await conn.OpenAsync();
        using var cmd = conn.CreateCommand();
        cmd.CommandText = """
            INSERT OR REPLACE INTO books
            (id, title, author, chapter_count, create_time, update_time)
            VALUES (@id, @title, @author, @chapter_count, @create_time, @update_time)
            """;
        cmd.Parameters.AddWithValue("@id", book.Id);
        cmd.Parameters.AddWithValue("@title", book.Title);
        // ... 其他参数
        await cmd.ExecuteNonQueryAsync();
    }
}
```

---

## 事务处理

批量操作时使用事务提升性能：

```csharp
public async Task SaveChaptersAsync(IEnumerable<ChapterEntity> chapters)
{
    using var conn = new SqliteConnection(_connectionString);
    await conn.OpenAsync();
    using var transaction = conn.BeginTransaction();
    try
    {
        foreach (var chapter in chapters)
        {
            using var cmd = conn.CreateCommand();
            cmd.Transaction = transaction;
            cmd.CommandText = "INSERT OR REPLACE INTO chapters ...";
            await cmd.ExecuteNonQueryAsync();
        }
        transaction.Commit();
    }
    catch
    {
        transaction.Rollback();
        throw;
    }
}
```

---

## 跨平台路径注意

不同平台的数据库存储路径不同，建议使用回退链策略：

```csharp
var basePath =
    GetNonEmptyPath(Environment.SpecialFolder.LocalApplicationData)
    ?? GetNonEmptyPath(Environment.SpecialFolder.Personal)
    ?? GetNonEmptyPath(Environment.SpecialFolder.ApplicationData)
    ?? AppContext.BaseDirectory;
```

> ⚠️ Android 上 `Environment.SpecialFolder.MyDocuments` 返回空字符串，必须使用回退链。

---

## 小结

- SQLite 是本地应用的最佳嵌入式数据库选择
- `Microsoft.Data.Sqlite` 提供轻量级的 ADO.NET 接口
- 始终使用参数化查询防止 SQL 注入
- 注意跨平台路径差异
- 批量操作使用事务提升性能

---

[返回首页](../../README.md)
