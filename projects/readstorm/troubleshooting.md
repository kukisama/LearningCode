# ReadStorm 排障手册

[返回首页](../../README.md) · 所属项目：[ReadStorm](.)

---

本文汇总 ReadStorm 开发过程中实际遇到的坑，按类别分组。每条记录包含**错误表现、根因分析、解决方案**，方便快速定位和复用。

---

## 一、Android 启动与崩溃

### 1.1 EmbedAssemblies 导致真机启动崩溃

**错误表现**：Android 真机安装后点击图标即闪退。logcat 输出：

```
E/monodroid-assembly: No assemblies found in '...'
```

模拟器上可能正常（因 FastDev 模式跳过了打包步骤）。

**根因**：Avalonia Android 默认不将 .NET 程序集嵌入 APK，真机运行时在 APK 内部找不到任何 dll。

**解决方案**：在 `ReadStorm.Android.csproj` 中强制嵌入：

```xml
<PropertyGroup>
  <EmbedAssembliesIntoApk>true</EmbedAssembliesIntoApk>
</PropertyGroup>
```

> 注意：此选项会增大 APK 体积，但这是真机运行的硬性要求。

---

### 1.2 DI 注册失败导致启动白屏/闪退

**错误表现**：应用启动后白屏或直接闪退，无 UI 显示。logcat 中可见 `System.InvalidOperationException` 或 `NullReferenceException` 发生在 `App.axaml.cs` 内。

**根因**：`App.axaml.cs` 中依赖注入解析或 ViewModel 初始化抛异常时，没有 try-catch 保护，异常直接导致整个应用崩溃。

**解决方案**：在 DI 解析处包裹 try-catch，失败时显示错误页面：

```csharp
try
{
    var mainViewModel = _serviceProvider.GetRequiredService<MainWindowViewModel>();
    singleView.MainView = new MainView { DataContext = mainViewModel };
}
catch (Exception e)
{
    AppLogger.LogFatalError($"初始化失败: {e}");
    singleView.MainView = new ErrorView { Message = e.Message };
}
```

---

### 1.3 未观察的异步任务导致闪退

**错误表现**：应用运行一段时间后突然崩溃，logcat 中无明显业务异常，仅有 `UnobservedTaskException`。

**根因**：fire-and-forget 异步任务（如后台预读、书源检测）抛出异常后无人观察，GC 回收 Task 时触发全局未处理异常。

**解决方案**：

1. 注册全局处理器防止闪退：

```csharp
TaskScheduler.UnobservedTaskException += (sender, args) =>
{
    AppLogger.LogError($"未观察的异步异常: {args.Exception}");
    args.SetObserved(); // 标记为已处理，防止进程终止
};
```

2. fire-and-forget 任务统一用安全包装：

```csharp
async void SafeFireAndForget(Func<Task> operation)
{
    try { await operation(); }
    catch (Exception e) { AppLogger.LogError(e.Message); }
}
```

---

## 二、路径与文件系统

### 2.1 Android 上 SpecialFolder 返回空字符串

**错误表现**：应用启动后功能异常——数据库创建失败、设置无法保存、日志不写入。根本原因是工作目录路径为空或相对路径。

```csharp
// 在 Android 上返回 ""
Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments)
```

**根因**：Android 不支持 `SpecialFolder.MyDocuments` 和 `SpecialFolder.ApplicationData`，这些调用直接返回空字符串。后续代码拿到空路径拼接数据库文件，导致各种操作失败。

**解决方案**：`WorkDirectoryManager.GetDefaultWorkDirectory()` 使用逐级回退链：

```csharp
var appData = Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData);
if (string.IsNullOrEmpty(appData))
    appData = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
if (string.IsNullOrEmpty(appData))
    appData = Path.Combine(AppContext.BaseDirectory, ".readstorm");
```

**影响范围**：`WorkDirectoryManager`、`AppLogger.ResolveLogDirectory()`、`RulePathResolver`、`SettingsViewModel.downloadPath` 初始值。所有依赖路径的模块都需要走这条回退链。

---

### 2.2 Android 工作目录迁移逻辑误判

**错误表现**：应用启动时触发不必要的目录迁移，导致数据嵌套或文件系统异常。

**根因**：`NormalizeAndMigrateWorkDirectory()` 中 `IsSameOrDirectChildOfAppDirectory()` 在 Android 上误判——Android 的工作目录天然位于应用数据目录内，该函数本应在桌面端防止用户把工作目录设到安装目录里，但 Android 上误触发。

**解决方案**：Android 平台直接跳过迁移：

```csharp
if (OperatingSystem.IsAndroid())
    return; // Android 工作目录由系统管理，无需迁移
```

---

### 2.3 URI 解析跨平台差异

**错误表现**：规则引擎在 Linux/Android 上解析书源链接时，把 `/chapter/123` 这样的相对路径当作 `file:///chapter/123` 处理，导致 HTTP 请求发到本地文件系统。

**根因**：`Uri.TryCreate("/path", UriKind.Absolute, out uri)` 在 Windows 上返回 `false`（斜杠不是合法的绝对 URI），但在 Linux/Android 上返回 `true` 且创建 `file:///path`。

**解决方案**：URL 解析时加 `IsFile` 过滤：

```csharp
public string ResolveUrl(string baseUrl, string relativeUrl)
{
    if (Uri.TryCreate(relativeUrl, UriKind.Absolute, out var absolute))
    {
        if (absolute.IsFile) return relativeUrl; // 过滤 file:// 协议
        return absolute.ToString();
    }
    return new Uri(new Uri(baseUrl), relativeUrl).ToString();
}
```

---

## 三、UI 渲染与主题

### 3.1 Emoji / Unicode 图标不显示

**错误表现**：在 Android 真机上，工具栏按钮完全不可见（桌面端正常）。按钮位置可点击但无视觉反馈。

**根因**：Avalonia 使用 Skia 自绘渲染，不加载系统 emoji 字体。桌面端 Skia 可能回退到系统字体，但 Android 的 Skia 不包含 emoji 字形，导致 Unicode 图标（如 🔍、📖）渲染为空。

**解决方案**：所有图标改用 PathIcon + StreamGeometry：

```xml
<!-- 错误：用 emoji -->
<Button Content="🔍" />

<!-- 正确：用 PathIcon -->
<Button>
  <PathIcon Data="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5
             16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61
             0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5z
             M9.5 14C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14
             9.5 14 12 11.99 14 9.5 14z" />
</Button>
```

> 这个问题在桌面端 **偶尔** 也会出现，取决于系统是否有对应字体。统一使用 PathIcon 是最安全的方案。

---

### 3.2 FontWeight 资源类型不兼容导致崩溃

**错误表现**：应用启动时崩溃，异常信息为 `InvalidCastException: Specified cast is not valid`，堆栈指向 Avalonia 主题加载。

**根因**：资源文件中 `CardTitleFontWeight` 等定义为 `x:String` 类型，但绑定目标是 `FontWeight` 属性。Avalonia 11.3 起强化了类型检查，不再隐式转换字符串到 `FontWeight`。

**解决方案**：

```xml
<!-- 修复前（崩溃） -->
<s:String x:Key="CardTitleFontWeight">SemiBold</s:String>

<!-- 修复后（正常） -->
<FontWeight x:Key="CardTitleFontWeight">SemiBold</FontWeight>
```

**影响文件**：`ReadStorm.Android/App.axaml`、`DebugTypography.axaml` 等包含 FontWeight 资源的文件。

---

### 3.3 Semi.Avalonia 版本不兼容

**错误表现**：应用启动崩溃或 UI 显示混乱——控件外观异常、布局错位。

**根因**：Semi.Avalonia 11.2.x 与 Avalonia 11.3.x 存在主题 API 变更，两者版本不匹配导致控件模板解析失败。

**解决方案**：Semi.Avalonia 升级到与 Avalonia 版本对应的版本（如 Avalonia 11.3.x 对应 Semi.Avalonia 11.3.x）。Desktop 和 Android 项目必须同步升级。

---

## 四、网络与 HTTP

### 4.1 Android 上 SocketsHttpHandler 不支持

**错误表现**：Android 上所有 HTTP 请求抛出 `PlatformNotSupportedException`。

**根因**：`SocketsHttpHandler` 是 .NET 的高性能 HTTP 处理器，但在 Android 平台不受支持（Android 使用自己的网络栈）。

**解决方案**：平台检测后回退到 `HttpClientHandler`：

```csharp
HttpMessageHandler handler = OperatingSystem.IsAndroid()
    ? new HttpClientHandler()
    : new SocketsHttpHandler();
var client = new HttpClient(handler);
```

---

### 4.2 HTTP 明文流量被 Android 禁止

**错误表现**：访问 HTTP（非 HTTPS）书源时请求失败，异常为 `UnknownServiceException: CLEARTEXT communication not permitted`。

**根因**：Android 9+ 默认禁止 HTTP 明文流量（Network Security）。许多书源网站没有 HTTPS。

**解决方案**：在 `AndroidManifest.xml` 中允许明文：

```xml
<application android:usesCleartextTraffic="true" />
```

或使用 `network_security_config.xml` 按域名细粒度控制。

---

### 4.3 SSL 证书校验失败

**错误表现**：某些书源访问时抛出 `SSLHandshakeException` 或 `CERTIFICATE_VERIFY_FAILED`。

**根因**：部分书源使用自签名证书或信任链不完整。

**解决方案**：仅在开发环境跳过证书校验（生产环境慎用）：

```csharp
var handler = new HttpClientHandler
{
    ServerCertificateCustomValidationCallback = (msg, cert, chain, errors) => true
};
```

---

## 五、外部链接与系统交互

### 5.1 Android 上 Process.Start(url) 报错

**错误表现**：桌面端 `Process.Start(url)` 能正常打开浏览器，但 Android 上抛出异常。

**根因**：Android 不支持通过 `Process.Start` 打开 URL。需要使用 Android 原生 Intent 机制。

**解决方案**：

```csharp
if (OperatingSystem.IsAndroid())
{
    var intent = new Intent(Intent.ActionView, Android.Net.Uri.Parse(url));
    intent.AddFlags(ActivityFlags.NewTask);
    Android.App.Application.Context.StartActivity(intent);
}
else
{
    Process.Start(new ProcessStartInfo(url) { UseShellExecute = true });
}
```

---

## 六、阅读器

### 6.1 目录跳章闪退

**错误表现**：在阅读页面打开目录后，点击某章节跳转时应用闪退或无响应。

**根因**：`ListBox.SelectedIndex` 默认双向绑定（`TwoWay`），用户点击目录项时 UI 写回索引，触发章节切换；但章节切换又更新了 `SelectedIndex`，形成循环或并发读写冲突。

**解决方案**：目录 `SelectedIndex` 改为单向绑定（仅用于高亮当前章），跳转改用按钮命令：

```xml
<!-- 修复前（双向绑定导致冲突） -->
<ListBox SelectedIndex="{Binding CurrentChapterIndex}" />

<!-- 修复后 -->
<ListBox SelectedIndex="{Binding CurrentChapterIndex, Mode=OneWay}">
  <ListBox.ItemTemplate>
    <DataTemplate>
      <Button Command="{Binding SelectTocChapterCommand}"
              CommandParameter="{Binding IndexNo}"
              Content="{Binding Title}" />
    </DataTemplate>
  </ListBox.ItemTemplate>
</ListBox>
```

---

## 七、编译与部署

### 7.1 Android 编译速度慢

**错误表现**：`dotnet build` Android 项目需要数分钟。

**根因**：.NET Android 编译流程包含 AOT、资源打包、程序集链接等步骤，默认流程较重。

**解决方案**：使用项目提供的一键脚本，内含编译优化参数：

```powershell
pwsh scripts/android-dev-oneclick.ps1 -NoEmulator
```

---

### 7.2 NuGet 恢复超时

**错误表现**：`dotnet restore` 卡住或超时，报网络错误。

**根因**：默认 NuGet 源（nuget.org）在某些网络环境下访问慢。

**解决方案**：配置华为云镜像源。在 `NuGet.config` 中添加：

```xml
<packageSources>
  <add key="huaweicloud" value="https://repo.huaweicloud.com/repository/nuget/v3/index.json" />
</packageSources>
```

---

## 八、logcat 常见警告（可忽略）

以下是 logcat 中经常出现但 **不影响功能** 的警告：

| 日志 | 含义 | 是否需要处理 |
|------|------|-------------|
| `W/monodroid-assembly: failed to load bundled assembly zh-CN/...resources.dll` | FastDev 调试模式跳过了本地化资源 | 否，Release 版本正常 |
| `E/FileUtils: err write to mi_exception_log` | MIUI 系统内部日志写入失败 | 否，与应用无关 |
| `W/Choreographer: Frame time includes N ms of delay` | 偶尔的渲染帧延迟 | 单次无需处理，频繁出现则排查 UI 线程阻塞 |

---

## 通用排查流程

```
1. 确认环境
   dotnet --info
   dotnet restore --verbosity detailed
   dotnet clean && dotnet build

2. 查看日志
   Windows:  %LOCALAPPDATA%/ReadStorm/logs/
   Linux:    ~/.local/share/ReadStorm/logs/
   macOS:    ~/Library/Application Support/ReadStorm/logs/
   Android:  adb logcat -s monodroid,ReadStorm

3. 隔离范围
   ├── 仅某平台出现？ → 平台特定问题（本文）
   ├── 所有平台出现？ → 业务逻辑问题
   ├── 编译阶段？     → 检查 SDK / NuGet / csproj
   └── 运行时崩溃？   → 查看异常堆栈

4. 调试工具
   桌面：Avalonia DevTools（Debug 模式按 F12）
   Android：adb logcat | grep ReadStorm
```

> 通用排障知识参见：[编译部署问题](../../foundation/troubleshooting/build-deploy-issues.md) · [Android 常见问题](../../foundation/troubleshooting/android-common-issues.md) · [UI 渲染问题](../../foundation/troubleshooting/ui-rendering-issues.md)

---

[返回首页](../../README.md) · 上一篇：[CI/CD 流水线](ci-cd-pipeline.md)
