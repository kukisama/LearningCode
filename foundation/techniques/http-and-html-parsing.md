# HTTP 请求与 HTML 解析

[返回首页](../../README.md) · 所属分类：[开发技术](.)

---

## HttpClient 使用

### 基本请求

```csharp
private readonly HttpClient _httpClient = new();

public async Task<string> GetPageAsync(string url, CancellationToken ct)
{
    var response = await _httpClient.GetAsync(url, ct);
    response.EnsureSuccessStatusCode();
    var bytes = await response.Content.ReadAsByteArrayAsync(ct);
    var encoding = DetectEncoding(bytes, response);
    return encoding.GetString(bytes);
}
```

### 请求头设置

```csharp
// 模拟浏览器请求，避免被服务器拒绝
_httpClient.DefaultRequestHeaders.UserAgent.ParseAdd(
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36");

var request = new HttpRequestMessage(HttpMethod.Get, url);
request.Headers.Add("Referer", baseUrl);
request.Headers.Add("Accept", "text/html");
```

### 超时与重试

```csharp
_httpClient.Timeout = TimeSpan.FromSeconds(15);

public async Task<string> GetWithRetryAsync(string url, int maxRetry = 3)
{
    for (int i = 0; i < maxRetry; i++)
    {
        try
        {
            return await _httpClient.GetStringAsync(url);
        }
        catch (HttpRequestException) when (i < maxRetry - 1)
        {
            await Task.Delay(1000 * (i + 1)); // 退避重试
        }
    }
    throw new Exception($"请求失败: {url}");
}
```

---

## AngleSharp HTML 解析

`AngleSharp` 是一个功能完整的 HTML/CSS 解析器，支持标准的 CSS 选择器。

### 基本使用

```csharp
using AngleSharp;
using AngleSharp.Html.Parser;

var parser = new HtmlParser();
var document = await parser.ParseDocumentAsync(htmlContent);

// 使用 CSS 选择器查找元素
var title = document.QuerySelector("h1.book-title")?.TextContent;
var author = document.QuerySelector("span.author")?.TextContent;

// 查找多个元素
var chapters = document.QuerySelectorAll("ul.chapter-list > li > a");
foreach (var chapter in chapters)
{
    var chapterTitle = chapter.TextContent.Trim();
    var chapterUrl = chapter.GetAttribute("href");
}
```

### CSS 选择器速查

| 选择器 | 含义 | 示例 |
|--------|------|------|
| `tag` | 标签名 | `div`, `a`, `h1` |
| `.class` | 类名 | `.book-title` |
| `#id` | ID | `#content` |
| `parent > child` | 直接子元素 | `ul > li` |
| `ancestor descendant` | 后代元素 | `div .title` |
| `[attr]` | 属性存在 | `[href]` |
| `[attr=value]` | 属性值 | `[class="main"]` |
| `:first-child` | 第一个子元素 | `li:first-child` |

---

## 编码处理

中文网站的编码可能是 GBK、GB2312 或 UTF-8，需要正确处理：

```csharp
private Encoding DetectEncoding(byte[] bytes, HttpResponseMessage response)
{
    // 优先从 Content-Type 头获取
    var charset = response.Content.Headers.ContentType?.CharSet;
    if (!string.IsNullOrEmpty(charset))
    {
        try { return Encoding.GetEncoding(charset); }
        catch { }
    }
    // 默认 UTF-8
    return Encoding.UTF8;
}
```

---

## 小结

- HTTP 请求注意设置 UserAgent、超时和重试
- AngleSharp 提供强大的 CSS 选择器 HTML 解析能力
- 中文网站需要正确处理字符编码

---

[返回首页](../../README.md)
