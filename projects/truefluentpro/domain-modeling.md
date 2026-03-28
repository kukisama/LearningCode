# 译见 Pro 领域建模

[返回首页](../../README.md) · 所属项目：[译见 Pro](.)

---

## 领域概述

译见 Pro 的领域模型围绕四个核心业务场景构建：**实时翻译**、**AI 终结点管理**、**媒体创作**、**批量处理**。与 ReadStorm 的纯领域模型不同，译见 Pro 的部分 Model 继承了 `ObservableObject` 以支持 Avalonia 数据绑定——这是务实 MVVM 架构下的取舍。

---

## 核心实体

### AI 终结点（AiEndpoint）

项目中最复杂的模型。一个终结点代表一个 AI 服务的连接配置，可以同时支持多种能力。

```csharp
[Flags]
public enum ModelCapability
{
    None = 0,
    Text = 1,           // 文字对话：洞察、复盘、快问
    Image = 2,          // 图片生成
    Video = 4,          // 视频生成
    SpeechToText = 8,   // 语音转文字
    TextToSpeech = 16   // 文字转语音
}

public class AiEndpoint : ObservableObject
{
    public string Id { get; set; }
    public string ProfileId { get; set; }         // 关联终结点档案
    public string Name { get; set; }
    public bool IsEnabled { get; set; }
    public EndpointApiType EndpointType { get; set; }
    public string BaseUrl { get; set; }
    public string ApiKey { get; set; }
    public string ApiVersion { get; set; }
    public AzureAuthMode AuthMode { get; set; }   // ApiKey vs AAD
    public List<AiModelEntry> Models { get; set; } // 此终结点下的模型列表

    // Azure Speech 专属字段
    public string SpeechSubscriptionKey { get; set; }
    public string SpeechRegion { get; set; }
    public SpeechCapability SpeechCapabilities { get; set; }
}
```

**设计要点**：
- `ModelCapability` 使用 `[Flags]` 位标记，一个终结点一次配置即可声明多种能力（`Text | Image`）
- 替代了早期文字/图片/视频各维护一套 Endpoint+Key+Auth 的冗余设计
- 继承 `ObservableObject` 的所有属性用 `SetProperty` 通知 UI

### 语音资源（SpeechResource）

语音服务跟 AI 终结点的接入方式本质不同（SDK 连接 vs HTTP 调用），因此独立建模：

```csharp
[Flags]
public enum SpeechCapability
{
    None = 0,
    RealtimeSpeechToText = 1,
    BatchSpeechToText = 2,
    TextToSpeech = 4
}

public enum SpeechVendorType
{
    Microsoft, OpenAI, Tencent, Alibaba, Other
}

public enum SpeechConnectorType
{
    MicrosoftSpeech,   // 传统 Azure Speech 资源
    AiSpeech,          // AI 语音资源（引用 AI 终结点）
    CustomSpeech       // 自定义连接
}

public class SpeechResource
{
    public string Id { get; set; }
    public string Name { get; set; }
    public SpeechVendorType Vendor { get; set; }
    public SpeechConnectorType ConnectorType { get; set; }
    public SpeechCapability Capabilities { get; set; }
    // 传统 Speech 字段 / AI 终结点引用...
}
```

**设计教训**：最初试图把语音资源也塞进 Endpoint Profile 体系，后来发现行不通——接入方式本质不同的服务不要强行统一抽象。

### 翻译条目（TranslationItem）

实时翻译的最小数据单元：

```csharp
public class TranslationItem : INotifyPropertyChanged
{
    public DateTime Timestamp { get; set; }
    public string OriginalText { get; set; }
    public string TranslatedText { get; set; }
    public bool HasBeenWrittenToFile { get; set; }
}
```

---

## 媒体创作领域

### 媒体会话（MediaGenSession）

创作工坊的核心实体，包含聊天记录和生成任务：

```csharp
public class MediaGenSession
{
    public string Id { get; set; }
    public string Name { get; set; }
    public DateTime CreatedAt { get; set; }
    public bool IsDeleted { get; set; }
    public string CanvasMode { get; set; }    // "Draw" / "Edit"
    public string MediaKind { get; set; }     // "Image" / "Video"
    public MediaSessionSourceInfo? Source { get; set; } // 分叉来源
    public List<MediaChatMessage> Messages { get; set; }
    public List<MediaGenTask> Tasks { get; set; }
    public List<MediaAssetRecord> Assets { get; set; }
}
```

**设计要点**：
- `Source` 字段记录会话的分叉来源——"编辑"功能实际上是 fork 一个新会话并拷贝参考图
- `CanvasMode` 历史数据可能为 null（早期版本没这个字段），读取时需要默认值兜底

### 媒体生成任务（MediaGenTask）

```csharp
public class MediaGenTask
{
    public string Id { get; set; }
    public string Prompt { get; set; }
    public string Status { get; set; }      // Pending / Running / Completed / Failed
    public string ResultPath { get; set; }   // 生成结果文件路径
    public DateTime CreatedAt { get; set; }
}
```

---

## 批量处理领域

### 批处理队列项（BatchQueueItem）

```csharp
public enum BatchQueueItemType
{
    Audio, Document, Video
}

public class BatchQueueItem : INotifyPropertyChanged
{
    public string Id { get; set; }
    public string FileName { get; set; }
    public string FilePath { get; set; }
    public BatchQueueItemType ItemType { get; set; }
    public string Status { get; set; }
    public double Progress { get; set; }
}
```

### 字幕时间线（SubtitleCue）

```csharp
public class SubtitleCue
{
    public int Index { get; set; }
    public TimeSpan StartTime { get; set; }
    public TimeSpan EndTime { get; set; }
    public string Text { get; set; }
}
```

---

## 配置领域

### AI 配置（AiConfig）

聚合了多种 AI 相关枚举和配置项：

```csharp
public enum AiProviderType { AzureOpenAI, OpenAiCompatible, Direct }
public enum EndpointApiType { AzureOpenAI, OpenAiCompatible }
public enum AzureAuthMode { ApiKey, AzureAD }
public enum TextApiProtocolMode { Auto, ChatCompletions, Completions }
public enum ImageApiRouteMode { Auto, Standard, Deployment }

public class AiConfig
{
    public string TextModelId { get; set; }
    public string ImageModelId { get; set; }
    public string VideoModelId { get; set; }
    public double Temperature { get; set; }
    public int MaxTokens { get; set; }
    // ... 更多配置
}
```

### 终结点档案模型（EndpointProfile）

声明式描述某种接入形态的 URL、认证、能力：

```
Models/EndpointProfiles/
├── EndpointProfile.cs           ← 档案主体
├── EndpointCapabilities.cs      ← 能力声明（allow/deny/inherit）
├── EndpointAuthConfig.cs        ← 认证配置
├── EndpointTextConfig.cs        ← 文字 API 路由
├── EndpointImageConfig.cs       ← 图片 API 路由
└── ...
```

对应的 JSON 档案存放在 `Assets/EndpointProfiles/Profiles/` 目录下。

---

## 模型设计原则

| 原则 | 说明 |
|------|------|
| **需要绑定的继承 ObservableObject** | UI 需要动态更新的 Model 用 `SetProperty`，纯数据传输的 Model 用普通属性 |
| **位标记表达组合能力** | `ModelCapability`、`SpeechCapability` 都用 `[Flags]` 枚举 |
| **独立抽象不同接入方式** | AI 终结点（HTTP）和语音资源（SDK）分开建模 |
| **历史数据兼容** | 新增字段必须有默认值，防止反序列化旧数据时崩溃 |
| **路径存储用相对路径** | SQLite 中存储路径一律使用 `/` 分隔的相对路径 |

---

[返回首页](../../README.md) · 上一篇：[项目结构](project-structure.md) · 下一篇：[设计决策](design-decisions.md)
