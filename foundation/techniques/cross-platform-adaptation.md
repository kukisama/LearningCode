# 跨平台适配

[返回首页](../../README.md) · 所属分类：[开发技术](.)

---

## 概述

.NET + Avalonia 提供了跨平台基础，但实际开发中仍有大量平台差异需要处理。本文总结通用的跨平台适配策略。

---

## 代码共享策略

清洁架构下各层的共享比例：

```
Domain 层          100% 共享
Application 层     100% 共享
Infrastructure 层  ~95% 共享（路径、权限有差异）
ViewModel 层       ~90% 共享（部分平台特定逻辑）
View 层            ~30% 共享（布局差异大）
```

---

## 平台差异处理

### 1. 文件路径

```csharp
// ❌ 硬编码路径分隔符
var path = "data\\books\\book1.db";

// ✅ 使用 Path.Combine
var path = Path.Combine("data", "books", "book1.db");
```

Android 特殊处理：

```csharp
// Android 上某些 SpecialFolder 返回空字符串
var basePath =
    GetNonEmptyPath(Environment.SpecialFolder.LocalApplicationData)
    ?? GetNonEmptyPath(Environment.SpecialFolder.Personal)
    ?? GetNonEmptyPath(Environment.SpecialFolder.ApplicationData)
    ?? AppContext.BaseDirectory;

string? GetNonEmptyPath(Environment.SpecialFolder folder)
{
    var p = Environment.GetFolderPath(folder);
    return string.IsNullOrEmpty(p) ? null : p;
}
```

### 2. 外部链接打开

```csharp
// 桌面端
Process.Start(new ProcessStartInfo { FileName = url, UseShellExecute = true });

// Android 端需要使用 Intent
var intent = new Intent(Intent.ActionView, AndroidUri.Parse(url));
intent.AddFlags(ActivityFlags.NewTask);
context.StartActivity(intent);
```

### 3. UI 适配

```
桌面端：侧边导航栏 + 宽内容区域
移动端：底部 Tab 栏 + 全屏内容 + 状态栏安全区域
```

### 4. 条件编译（少量使用）

```csharp
#if ANDROID
    var path = Android.App.Application.Context.GetExternalFilesDir(null)?.AbsolutePath;
#else
    var path = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments);
#endif
```

> 💡 优先使用依赖注入和接口抽象来隔离平台差异，而非条件编译。

---

## 推荐做法

| 策略 | 说明 |
|------|------|
| 接口抽象 | 定义 `ISystemBridge` 接口，各平台各自实现 |
| DI 注入 | 启动时注入平台对应的实现 |
| 桥接类 | 封装所有平台特定调用到一个类 |
| 少用条件编译 | `#if` 只用于极少数无法抽象的场景 |

---

## 小结

- 业务逻辑层几乎 100% 共享
- UI 层根据平台特点分别设计
- 平台差异通过接口抽象和桥接类隔离
- 关键差异点：文件路径、外链打开、权限、UI 布局

---

[返回首页](../../README.md)
