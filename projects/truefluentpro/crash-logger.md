# CrashLogger 与崩溃诊断体系

[返回首页](../../README.md) · 所属项目：[译见 Pro](README.md)

---

## 这东西是干嘛的

桌面软件跑在用户自己电脑上，崩了看不到任何现场。CrashLogger 就是给程序装了一个"黑匣子"：崩溃那一刻，自动把之前的操作轨迹、当时的系统状态写到本地文件。用户把文件发过来，就能还原崩溃前发生了什么。

总共 318 行代码，不到一天写完，但后面帮快速定位了很多次崩溃。

---

## 技术设计

### 核心架构

CrashLogger 是一个纯静态类（`Services/CrashLogger.cs`，318 行），不依赖任何第三方库。

设计原则：
1. **零配置**：启动时一行 `CrashLogger.Initialize()` 即可
2. **零依赖**：不用 NLog、Serilog 等日志框架——崩溃时这些框架本身可能也已失效
3. **防御性到极致**：所有方法内部都有 `try/catch`——崩溃记录器本身绝不能成为崩溃源

### 三大核心能力

#### 1. 面包屑轨迹（Breadcrumb Trail）

```csharp
CrashLogger.AddBreadcrumb("用户点击了翻译按钮");
CrashLogger.AddBreadcrumb($"开始调用 API: {endpoint}");
```

- 最多保留最近 **200 条**（环形缓冲，`ConcurrentQueue`）
- 标记了 `[Conditional("DEBUG")]`，Release 版零开销
- 崩溃时按时间倒序写入报告

#### 2. 运行时诊断快照

崩溃瞬间自动采集 13+ 项系统指标：WorkingSet / PrivateMemory / GCTotalMemory / ThreadCount / HandleCount / GC Gen0/1/2 / ProcessorTime / Uptime / Is64BitProcess / DotNetVersion。

排查"内存溢出 vs 线程死锁 vs 句柄耗尽"时价值巨大。

#### 3. 分层日志目录回退

```
1. AppData/Local/TrueFluentPro/CrashLogs/
2. ./CrashLogs/
3. Temp/TrueFluentPro-CrashLogs/
```

每一层都有 `try/catch`，确保总能找到可写位置。

### 集成点

CrashLogger 嵌入了 9 个关键模块：App.axaml.cs、Program.cs、MainWindow.axaml.cs、BatchProcessingViewModel、SpeechTranslationService、MediaSessionViewModel、AiInsightService、AppLogService、ConfigurationService。

---

## 经验总结

### 做对了什么

1. **早期投入**：项目规模还小时就建了，后期所有新模块自动受益
2. **零依赖设计**：崩溃时依赖越少越可靠
3. **`[Conditional("DEBUG")]`**：面包屑只在调试版生效，正式版零开销
4. **防御性嵌套 try/catch**：报告写入代码本身也包在异常处理中

### 踩过的坑

1. **日志目录权限**：最初只写程序目录，企业客户权限不足。后改为三级回退
2. **面包屑太多反而噪音**：最初无上限，加了 200 条环形缓冲后信噪比提升
3. **Release 版面包屑被编译器移除**：有意为之的权衡——Release 版优先保证性能

### 对其他项目的建议

- 任何桌面/客户端应用都应该有类似机制，200-300 行足够
- 不要用第三方日志框架做崩溃记录
- 面包屑 + 运行时诊断 + 异常栈，三者组合覆盖 90% 崩溃排查场景
- 投入产出比极高：一次性投入，长期受益

---

[返回首页](../../README.md) · 上一篇：[Markdown 渲染自研](markdown-rendering.md) · 下一篇：[音频回音与双轨录制](audio-echo-dual-track.md)
