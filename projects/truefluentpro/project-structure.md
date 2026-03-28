# 译见 Pro 项目结构

[返回首页](../../README.md) · 所属项目：[译见 Pro](.)

---

## 整体架构

译见 Pro 采用**单项目 MVVM** 架构，没有像 ReadStorm 那样做多项目 Clean Architecture 分层，而是在同一个项目内通过目录划分职责边界。这是一个务实的选择——项目由个人/小团队开发，多数 Service 在起步时没有接口，后期逐步补充；DI 容器也是渐进引入的。

```
TrueFluentPro/
├── TrueFluentPro.sln           ← 解决方案文件
├── TrueFluentPro.csproj        ← 单项目（.NET 10 WinExe）
├── App.axaml(.cs)              ← 应用入口、DI 容器注册
├── Program.cs                  ← 启动点、全局异常处理
├── MainWindow.axaml(.cs)       ← 主窗口壳层
│
├── Models/                     ← 领域模型
├── ViewModels/                 ← ViewModel 层
├── Views/                      ← 视图层
├── Services/                   ← 服务层
├── Controls/                   ← 自定义控件
├── Helpers/                    ← 工具类
├── Styles/                     ← 全局样式
├── Assets/                     ← 静态资源
│
├── tools/                      ← 独立工具（不参与主程序编译）
│   ├── Updater/                ← 自动更新器（独立 csproj）
│   └── IconTool/               ← 图标处理工具（独立 csproj）
│
└── Docs/                       ← 项目文档
    ├── learning/               ← 知识库（本手册）
    └── 经验教训/               ← 实战经验记录
```

> 注：`tools/` 下的 `.cs` 文件被 csproj 显式排除编译（`<Compile Remove="tools\**\*.cs" />`），每个工具有自己的 csproj 独立构建。Updater 在主程序构建后自动编译并拷贝到输出目录。

---

## 分层职责

### Models 层 - 领域模型

**职责**：定义业务数据结构。部分 Model 继承 `ObservableObject` 以支持 UI 绑定。

```
Models/
├── AiEndpoint.cs                  ← AI 终结点（统一模型，ModelCapability 位标记）
├── AiConfig.cs                    ← AI 配置（文字/图片/视频的模型与参数）
├── AzureSpeechConfig.cs           ← 语音服务配置
├── SpeechResource.cs              ← 语音资源（传统 Speech vs AI 语音）
├── MediaGenSession.cs             ← 媒体创作会话
├── MediaGenTask.cs                ← 媒体生成任务
├── MediaGenConfig.cs              ← 媒体生成配置
├── BatchQueueItem.cs              ← 批处理队列项
├── BatchTaskItem.cs               ← 批处理任务项
├── TranslationItem.cs             ← 翻译条目
├── SubtitleCue.cs                 ← 字幕时间线条目
├── AudioDeviceInfo.cs             ← 音频设备信息
├── AudioSourceMode.cs             ← 音频输入模式枚举
├── RecordingMode.cs               ← 录音模式枚举
├── EndpointProfiles/              ← 终结点档案模型
│   ├── EndpointProfile.cs
│   ├── EndpointCapabilities.cs
│   └── ...
└── ...（32+ 文件）
```

**关键设计点**：
- `AiEndpoint` 用 `ModelCapability` 位标记（`Text=1, Image=2, Video=4, Audio=8, Realtime=16`）表达终结点能力，一个对象替代了旧的三套冗余配置
- 需要 UI 绑定的 Model 继承 `ObservableObject` + `SetProperty`，ViewModel 用代理属性透传

### ViewModels 层 - 视图模型

**职责**：UI 逻辑、状态管理、用户交互处理。

```
ViewModels/
├── MainWindowViewModel.cs               ← 主窗口 VM（partial class，拆为 3 个文件）
├── MainWindowViewModel.Core.cs          ← 核心生命周期
├── MainWindowViewModel.Commands.cs      ← 命令定义
├── MainWindowViewModel.TranslationAndUi.cs ← 翻译与 UI 状态
├── SettingsViewModel.cs                 ← 设置壳层 VM（组合 8 个 Section）
├── BatchProcessingViewModel.cs          ← 批量处理 VM（2349 行，仍偏大）
├── MediaStudioViewModel.cs              ← 媒体工作室 VM
├── MediaSessionViewModel.cs             ← 媒体会话 VM（含聊天流式渲染）
├── MediaCenterV2ViewModel.cs            ← 媒体中心 V2 VM
├── AiInsightViewModel.cs                ← AI 洞察 VM
├── FloatingSubtitleViewModel.cs         ← 浮动字幕 VM
├── FloatingInsightViewModel.cs          ← 浮动洞察 VM
├── AudioDevicesViewModel.cs             ← 音频设备选择 VM
├── PlaybackViewModel.cs                 ← 回放 VM
├── Settings/                            ← 设置分区 VM
│   ├── SubscriptionSectionVM.cs         ← 订阅鉴权
│   ├── AiBaseSectionVM.cs               ← AI 基础配置
│   ├── RecordingSectionVM.cs            ← 录音存储
│   ├── InputRecognitionSectionVM.cs     ← 输入识别
│   ├── SubtitleSectionVM.cs             ← 字幕文本
│   ├── InsightSectionVM.cs              ← 洞察
│   ├── ReviewSectionVM.cs               ← 复盘
│   └── VideoGenSectionVM.cs             ← Media Studio
└── EndpointTesting/                     ← 终结点测试 VM
```

**关键设计点**：
- `MainWindowViewModel` 用 `partial class` 拆成 3 个文件，避免单文件过大
- `SettingsViewModel` 是纯壳层（~260 行），真正的逻辑在 8 个 `SectionVM` 中
- 所有 ViewModel 继承 `ViewModelBase`（包装 `ObservableObject`）

### Views 层 - 视图

**职责**：纯 UI 展示，通过 AXAML 数据绑定连接 ViewModel。

```
Views/
├── LiveTranslationView.axaml(.cs)       ← 实时翻译页面
├── ReviewModeView.axaml(.cs)            ← 复盘模式页面
├── BatchCenterView.axaml(.cs)           ← 批量处理中心
├── MediaStudioView.axaml(.cs)           ← 媒体工作室
├── MediaCenterV2View.axaml(.cs)         ← 媒体中心 V2
├── SettingsView.axaml(.cs)              ← 设置页面
├── AboutView.axaml(.cs)                 ← 关于页面
├── HelpView.axaml(.cs)                  ← 帮助页面
├── FloatingSubtitleWindow.axaml(.cs)    ← 浮动字幕窗口
├── FloatingInsightWindow.axaml(.cs)     ← 浮动洞察窗口
├── ImagePreviewWindow.axaml(.cs)        ← 图片预览窗口
├── EndpointCreateDialog.axaml(.cs)      ← 终结点创建对话框
├── ReferenceImageCropWindow.axaml(.cs)  ← 参考图裁剪窗口
├── Settings/                            ← 设置分区视图
└── EndpointTesting/                     ← 终结点测试视图
```

### Services 层 - 服务

**职责**：业务逻辑实现。是项目中最厚的一层。

```
Services/
├── 核心基础设施
│   ├── ConfigurationService.cs          ← 配置持久化（Singleton）
│   ├── CrashLogger.cs                   ← 崩溃诊断黑匣子（静态类）
│   ├── AppLogService.cs                 ← 应用日志（静态单例）
│   ├── PathManager.cs                   ← 路径管理（静态单例）
│   └── UpdateService.cs                 ← 自动更新
│
├── AI 服务
│   ├── AiInsightService.cs              ← AI 洞察分析
│   ├── AiImageGenService.cs             ← AI 图片生成
│   ├── AiVideoGenService.cs             ← AI 视频生成
│   ├── AiMediaServiceBase.cs            ← AI 媒体服务基类
│   ├── AiEndpointModelDiscoveryService.cs ← 模型发现
│   └── AiAudioTranscriptionService.cs   ← 音频转写
│
├── 语音与音频
│   ├── SpeechTranslationService.cs      ← 语音翻译核心（1255 行）
│   ├── SpeechBatchApiClient.cs          ← Batch API 客户端
│   ├── SpeechResourceRuntimeResolver.cs ← 语音资源运行时解析
│   ├── AudioFormatConverter.cs          ← 音频格式转换
│   ├── Audio/                           ← 音频采集子目录
│   └── RealtimeTranslationServiceFactory.cs ← 实时翻译工厂
│
├── 终结点管理
│   ├── EndpointProfiles/                ← 终结点档案库
│   ├── EndpointTesting/                 ← 终结点批量测试
│   ├── EndpointTemplateService.cs       ← 终结点模板
│   └── ModelRuntimeResolver.cs          ← 模型运行时解析
│
├── 存储层
│   ├── Storage/                         ← SQLite 存储（Repository 接口 + 实现）
│   │   ├── ISqliteDbService.cs
│   │   ├── SqliteDbService.cs
│   │   ├── ICreativeSessionRepository.cs
│   │   ├── CreativeSessionRepository.cs
│   │   └── ...
│   └── BlobStorageService.cs            ← Azure Blob 存储
│
├── UI 辅助
│   ├── FloatingSubtitleManager.cs       ← 浮动字幕管理
│   ├── FloatingInsightManager.cs        ← 浮动洞察管理
│   ├── MarkdownContentLoader.cs         ← Markdown 文件加载
│   └── ImageCropService.cs              ← 图片裁剪
│
└── 其他
    ├── WebSearch/                        ← 网页搜索引擎
    ├── SubtitleFileParser.cs            ← 字幕文件解析
    ├── SubtitleSyncService.cs           ← 字幕同步
    └── BatchTranscriptionParser.cs      ← 批处理结果解析
```

### Controls 层 - 自定义控件

```
Controls/
├── Markdown/                            ← 自研 Markdown 渲染引擎（8 文件，2666 行）
│   ├── MarkdownRenderer.cs              ← 核心引擎
│   ├── CodeHighlighter.cs               ← 代码高亮
│   ├── SelectionManager.cs              ← 跨块文本选中
│   ├── SmoothStreamingAnimator.cs       ← 流式逐字动画
│   ├── DialogExporter.cs                ← 对话导出
│   ├── DialogSearchEngine.cs            ← 对话内搜索
│   ├── MarkdownTheme.cs                 ← 主题 Token
│   └── IDialogMessage.cs               ← 解耦接口
├── ChatMarkdownBlock.cs                 ← Markdown 渲染薄壳入口
├── ConfigurableTextEditor.cs            ← 可配置文本编辑器
├── ViewportLazyImage.cs                 ← 视口懒加载图片
├── FaviconImage.cs                      ← 网站图标控件
├── EndpointTypeIcon.cs                  ← 终结点类型图标
├── SearchPanelManager.cs                ← 搜索面板管理
└── ...（23+ 文件）
```

---

## DI 注册策略

DI 注册集中在 `App.axaml.cs`，分为四个层级：

| 层级 | 注册方式 | 典型示例 |
|------|---------|---------|
| SQLite 存储层 | Singleton + 接口 | `ISqliteDbService` → `SqliteDbService` |
| 基础服务 | Singleton + 接口 | `IEndpointProfileCatalogService` → `EndpointProfileCatalogService` |
| AI 服务 | Singleton + 工厂 | `IAiInsightService`（含工厂 lambda 注入 TokenProvider） |
| ViewModel | Singleton | `SettingsViewModel`、`MainWindowViewModel` |

**注意**：并非所有 Service 都注册了 DI。历史遗留的一些 Service 仍是手动 `new` 或静态单例（`PathManager.Instance`、`AppLogService.Instance`、`CrashLogger` 静态类）。新增 Service 要求先定义接口再实现。

---

## 构建配置

```xml
<TargetFramework>net10.0</TargetFramework>
<OutputType>WinExe</OutputType>
```

- 构建命令：`dotnet build`
- 无测试项目
- `tools/` 下代码不参与主编译，各自独立 csproj
- Updater 在主程序构建后自动编译并拷贝到输出目录（仅 Windows）
- macOS 构建时添加 `MACOS_BUILD` 条件编译符号，排除 Windows 专属依赖

---

[返回首页](../../README.md) · 上一篇：[项目概览](README.md) · 下一篇：[领域建模](domain-modeling.md)
