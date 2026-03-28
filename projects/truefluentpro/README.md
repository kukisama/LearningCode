# 译见 Pro（TrueFluentPro）项目专题

[返回首页](../../README.md)

---

译见 Pro 是一个基于 .NET 10 + Avalonia 11.3 + FluentAvaloniaUI 的桌面应用，核心场景是**实时语音翻译与 AI 辅助内容生产**。它把现场的声音转化为字幕，让信息即时可见；用智能复盘把零散的片段整理为可追溯的结论与行动项；同时集成了 AI 图片/视频生成的创作工坊。

本目录收录与译见 Pro 项目直接相关的架构决策、领域建模、经验教训等专题内容。通用技术知识请参阅 [基础知识](../../foundation/) 部分。

---

## 文档索引

| 文档 | 说明 |
|------|------|
| [项目结构](project-structure.md) | 目录布局、分层设计、DI 注册策略 |
| [领域建模](domain-modeling.md) | 核心实体与模型（终结点、会话、批处理、媒体创作） |
| [设计决策](design-decisions.md) | 技术选型理由、架构取舍与踩坑记录 |
| [排障手册](troubleshooting.md) | 译见 Pro 特有的问题与解决方案 |
| [经验：皇帝类拆分](god-class.md) | 3738 行大类的渐进拆分实战 |
| [经验：配置中心三版迭代](config-center-evolution.md) | 模态对话框 → 瀑布流 → 分区 Section |
| [经验：Markdown 渲染自研](markdown-rendering.md) | 弃用现成组件、自研 2666 行引擎 |
| [经验：CrashLogger 崩溃诊断](crash-logger.md) | 318 行零依赖黑匣子 |
| [经验：音频回音与双轨录制](audio-echo-dual-track.md) | 回音消除的真实前提与分轨方案 |
| [经验：APIM 与多厂商终结点](apim-endpoint-management.md) | 终结点档案库与"二权分立" |
| [经验：SQLite 存储迁移](sqlite-migration.md) | 从 JSON 到 SQLite 的 7 阶段迁移 |
| [经验：UI 设计演进](ui-design-evolution.md) | 工作台思维与 Avalonia 布局坑 |

---

## 快速了解

### 技术栈

| 层 | 技术 |
|----|------|
| UI 框架 | Avalonia 11.3.11 + FluentAvaloniaUI 2.5 |
| MVVM | CommunityToolkit.Mvvm 8.4 |
| 语音 | Azure Speech SDK 1.48.1 |
| 音频 | NAudio 2.2.1 + NAudio.Lame 2.1.0 |
| AI | Azure OpenAI / OpenAI（HTTP 直调） |
| 存储 | Microsoft.Data.Sqlite 9.0.4 |
| Markdown | Markdig 1.1.1（解析）+ 自研渲染引擎 |
| DI | Microsoft.Extensions.DependencyInjection 10.0.3 |

### 功能模块

```
译见 Pro
├── 实时翻译（Live）     ← 语音识别/翻译、浮动字幕、会话录音
├── 复盘洞察（Review）   ← AI 分析会话、提炼摘要与行动项
├── 批量处理（Batch）    ← Azure Speech Batch API 批量生成字幕
├── 创作工坊（Studio）   ← AI 图片/视频生成（DALL·E、Sora 2）
└── 配置中心（Settings） ← 多订阅管理、终结点档案库、音频参数
```

### 项目结构概览

```
TrueFluentPro/
├── App.axaml(.cs)              ← 应用入口、DI 容器配置
├── MainWindow.axaml(.cs)       ← 主窗口壳层
├── Models/                     ← 领域模型（32+ 文件）
│   └── EndpointProfiles/       ← 终结点档案模型
├── ViewModels/                 ← ViewModel 层（22+ 文件）
│   ├── Settings/               ← 设置分区 VM（8 个 SectionVM）
│   └── EndpointTesting/        ← 终结点测试 VM
├── Views/                      ← 视图层（26+ 文件）
│   ├── Settings/               ← 设置分区视图
│   └── EndpointTesting/        ← 终结点测试视图
├── Services/                   ← 服务层（52+ 文件）
│   ├── Audio/                  ← 音频采集与处理
│   ├── EndpointProfiles/       ← 终结点档案库
│   ├── EndpointTesting/        ← 终结点批量测试
│   ├── Storage/                ← SQLite 存储层
│   └── WebSearch/              ← 网页搜索引擎
├── Controls/                   ← 自定义控件（23+ 文件）
│   └── Markdown/               ← 自研 Markdown 渲染引擎
├── Helpers/                    ← 工具类
├── Styles/                     ← 全局样式
├── Assets/                     ← 资源文件、终结点档案 JSON
└── tools/                      ← 独立工具（Updater、IconTool 等）
```

---

## 与 ReadStorm 的对比

| 维度 | ReadStorm | 译见 Pro |
|------|-----------|---------|
| 定位 | 跨平台阅读应用 | AI 辅助实时翻译与内容生产 |
| 架构 | 严格 Clean Architecture（四层分离） | 务实 MVVM（单项目、按功能分目录） |
| 平台 | Windows + Linux + macOS + Android | 主力 Windows，代码按跨平台组织 |
| 存储 | SQLite + JSON 文件 | SQLite（从 JSON 迁移） |
| 测试 | 有独立测试项目 | 无测试项目（计划中） |
| 外部服务 | 无 | Azure Speech、Azure OpenAI、Blob Storage |
| 代码规模 | 中等 | 较大（50+ Service、22+ ViewModel） |

---

[返回首页](../../README.md) · 下一篇：[项目结构](project-structure.md)
