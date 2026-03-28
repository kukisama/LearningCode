# Android 常见问题

[返回首页](../../README.md) · 所属分类：[故障排查](.)

---

## EmbedAssemblies 问题

### 现象
应用安装到真机后启动崩溃，Logcat 显示 `No assemblies found`。

### 原因
.NET Android 项目 Debug 模式默认 `EmbedAssembliesIntoApk=false`，通过网络从开发机加载程序集。

### 解决
构建时设置 `EmbedAssembliesIntoApk=true`，或在 `.csproj` 中配置。

---

## 文件路径问题

### 现象
`Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments)` 在 Android 上返回空字符串。

### 解决
使用回退链：

```csharp
var basePath =
    GetNonEmptyPath(Environment.SpecialFolder.LocalApplicationData)
    ?? GetNonEmptyPath(Environment.SpecialFolder.Personal)
    ?? GetNonEmptyPath(Environment.SpecialFolder.ApplicationData)
    ?? AppContext.BaseDirectory;
```

---

## 外部链接打开失败

### 现象
`Process.Start(url)` 报 `No such file or directory`。

### 解决
使用 `Intent`：

```csharp
var intent = new Intent(Intent.ActionView, AndroidUri.Parse(url));
intent.AddFlags(ActivityFlags.NewTask);
Application.Context.StartActivity(intent);
```

---

## URI 解析差异

### 现象
相对路径 `/chapter/123` 在 Linux/Android 上被解析为 `file:///chapter/123`。

### 原因
`Uri.TryCreate("/path", UriKind.Absolute)` 在 Unix 系统上返回 `true`。

### 解决
```csharp
if (Uri.TryCreate(relativeUrl, UriKind.Absolute, out var absolute))
{
    if (absolute.IsFile)
        return new Uri(new Uri(baseUrl), relativeUrl).ToString();
    return absolute.ToString();
}
return new Uri(new Uri(baseUrl), relativeUrl).ToString();
```

---

## 存储权限问题

Android 10+ Scoped Storage 限制外部存储访问。

- 使用 `GetExternalFilesDir(null)` 获取应用私有外部存储（无需权限）
- 仅 Android 9 及以下保留 `WRITE_EXTERNAL_STORAGE`：
  ```xml
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
                   android:maxSdkVersion="28" />
  ```

---

## 沉浸式状态栏

Avalonia 11.3+ 使用 `InsetsManager`：

```csharp
var insetsManager = TopLevel.GetTopLevel(this)?.InsetsManager;
if (insetsManager != null)
{
    insetsManager.DisplayEdgeToEdgePreference = true;
}
TopLevel.AutoSafeAreaPadding = false;
```

---

## 主题兼容性

Android 项目必须继承 `Theme.AppCompat` 系列：

```xml
<style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar" />
```

---

## 排查工具

```bash
adb logcat -s monodroid:* Avalonia:* *:E
adb shell ls /data/data/com.myapp/files/
adb pull /data/data/com.myapp/files/logs/
```

---

## 小结

| # | 问题 | 根本原因 | 关键解决方案 |
|---|------|----------|-------------|
| 1 | EmbedAssemblies | .NET Android 部署模式 | 设置为 true |
| 2 | 文件路径为空 | Android 沙箱机制 | 回退链策略 |
| 3 | 外链打不开 | Process.Start 不支持 | 使用 Intent |
| 4 | URI 解析差异 | Unix 路径规则 | IsFile 过滤 |
| 5 | 存储权限 | Scoped Storage | GetExternalFilesDir |

---

[返回首页](../../README.md)
