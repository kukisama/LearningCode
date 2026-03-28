# C# 编程点滴

> 基于 .NET + Avalonia 的跨平台开发知识库

---

## 关于

本知识库分为两部分：

- **基础知识**：项目无关的通用技术知识（C#、.NET、Avalonia、架构模式、开发技巧）
- **项目专题**：特定项目的设计决策、领域建模和实现细节

无论你是 C# 初学者，还是想了解 Avalonia 跨平台开发的进阶开发者，都能从中找到有价值的内容。

---

## 基础知识

### 平台与语言

| 文档 | 说明 |
|------|------|
| [C# 与 .NET 平台概述](foundation/platform/csharp-dotnet-overview.md) | 语言历史、平台演进、核心优势 |
| [C# 核心特性](foundation/platform/csharp-core-features.md) | 类型系统、模式匹配、record、可空引用 |
| [async/await 模式](foundation/platform/async-await-pattern.md) | 异步编程、CancellationToken、并发控制 |
| [LINQ 与集合操作](foundation/platform/linq-and-collections.md) | 查询表达式、链式操作、性能考量 |
| [依赖注入](foundation/platform/dependency-injection.md) | DI 容器、服务注册、生命周期管理 |

### 框架

| 文档 | 说明 |
|------|------|
| [Avalonia 框架介绍](foundation/framework/avalonia-introduction.md) | 跨平台 UI 框架的特点与生态 |
| [同类框架对比](foundation/framework/framework-comparison.md) | Avalonia vs MAUI vs Electron vs Flutter |
| [Avalonia UI 开发](foundation/framework/avalonia-ui-development.md) | AXAML、布局、控件、样式 |
| [ViewModel 与数据绑定](foundation/framework/viewmodel-databinding.md) | 数据绑定、转换器、CommunityToolkit.Mvvm |

### 架构模式

| 文档 | 说明 |
|------|------|
| [清洁架构](foundation/patterns/clean-architecture.md) | 分层原则、依赖方向、层间通信 |
| [MVVM 模式](foundation/patterns/mvvm-pattern.md) | ViewModel 设计、命令模式、可测试性 |
| [测试策略](foundation/patterns/testing-strategy.md) | xUnit、测试金字塔、测试范围规划 |

### 开发技巧

| 文档 | 说明 |
|------|------|
| [SQLite 数据访问](foundation/techniques/sqlite-data-access.md) | Microsoft.Data.Sqlite 使用实践 |
| [HTTP 与 HTML 解析](foundation/techniques/http-and-html-parsing.md) | HttpClient + AngleSharp |
| [跨平台适配](foundation/techniques/cross-platform-adaptation.md) | 平台差异处理策略 |
| [编写测试用例](foundation/techniques/writing-tests.md) | xUnit Fact/Theory、AAA 模式 |

### 打包发布

| 文档 | 说明 |
|------|------|
| [桌面端打包](foundation/packaging/desktop-packaging.md) | dotnet publish、FDD vs SCD |
| [Android 打包](foundation/packaging/android-packaging.md) | APK 构建、签名、关键配置 |

### 排障

| 文档 | 说明 |
|------|------|
| [编译部署问题](foundation/troubleshooting/build-deploy-issues.md) | SDK、NuGet、编译错误 |
| [Android 常见问题](foundation/troubleshooting/android-common-issues.md) | EmbedAssemblies、路径、权限 |
| [UI 渲染问题](foundation/troubleshooting/ui-rendering-issues.md) | Emoji/Skia、字体、主题 |

### 环境与资源

| 文档 | 说明 |
|------|------|
| [开发环境配置](foundation/environment/dev-environment-setup.md) | IDE、SDK、工具链 |
| [学习资源](foundation/environment/learning-resources.md) | 学习路线、官方文档、推荐书籍 |

### 附录

| 文档 | 说明 |
|------|------|
| [术语表](foundation/appendix/glossary.md) | 常见技术术语速查 |
| [参考链接](foundation/appendix/reference-links.md) | 官方文档、社区资源 |

---

## 项目专题

### ReadStorm

> 基于 .NET + Avalonia 的跨平台阅读应用

| 文档 | 说明 |
|------|------|
| [项目概览](projects/readstorm/README.md) | 项目简介与文档索引 |
| [项目结构](projects/readstorm/project-structure.md) | 解决方案分层、各层职责 |
| [领域建模](projects/readstorm/domain-modeling.md) | 核心实体与关系 |
| [设计决策](projects/readstorm/design-decisions.md) | 技术选型、架构取舍、踩坑记录 |
| [规则引擎](projects/readstorm/rules-engine.md) | JSON 书源规则设计 |
| [CI/CD 流水线](projects/readstorm/ci-cd-pipeline.md) | GitHub Actions 自动构建发布 |

### 译见 Pro（TrueFluentPro）

> 基于 .NET 10 + Avalonia 11.3 的 AI 辅助实时翻译与内容生产桌面应用

| 文档 | 说明 |
|------|------|
| [项目概览](projects/truefluentpro/README.md) | 项目简介、技术栈与文档索引 |
| [项目结构](projects/truefluentpro/project-structure.md) | 目录布局、分层设计、DI 注册策略 |
| [领域建模](projects/truefluentpro/domain-modeling.md) | 核心实体（终结点、会话、批处理、媒体创作） |
| [设计决策](projects/truefluentpro/design-decisions.md) | 技术选型理由、架构取舍 |
| [排障手册](projects/truefluentpro/troubleshooting.md) | 译见 Pro 特有的问题与解决方案 |

**经验教训**（实战深度复盘，与上方文档同目录）：

| 文档 | 说明 |
|------|------|
| [皇帝类拆分](projects/truefluentpro/god-class.md) | 3738 行大类的渐进拆分实战 |
| [配置中心三版迭代](projects/truefluentpro/config-center-evolution.md) | 模态对话框 → 瀑布流 → 分区 Section |
| [Markdown 渲染自研](projects/truefluentpro/markdown-rendering.md) | 弃用现成组件、自研 2666 行引擎 |
| [CrashLogger 崩溃诊断](projects/truefluentpro/crash-logger.md) | 318 行零依赖黑匣子 |
| [音频回音与双轨录制](projects/truefluentpro/audio-echo-dual-track.md) | 回音消除前提与分轨方案 |
| [APIM 与多厂商终结点](projects/truefluentpro/apim-endpoint-management.md) | 终结点档案库与"二权分立" |
| [SQLite 存储迁移](projects/truefluentpro/sqlite-migration.md) | JSON → SQLite 的 7 阶段迁移 |
| [UI 设计演进](projects/truefluentpro/ui-design-evolution.md) | 工作台思维与 Avalonia 布局坑 |

---

## 快速开始

新手建议阅读顺序：

1. [C# 与 .NET 平台概述](foundation/platform/csharp-dotnet-overview.md)
2. [Avalonia 框架介绍](foundation/framework/avalonia-introduction.md)
3. [开发环境配置](foundation/environment/dev-environment-setup.md)
4. [清洁架构](foundation/patterns/clean-architecture.md)
5. [Avalonia UI 开发](foundation/framework/avalonia-ui-development.md)

遇到问题？→ [排障](foundation/troubleshooting/)

---

## 目录结构

```
learning/
├── README.md              ← 本文件
├── CHANGELOG.md           ← 变更记录
├── foundation/            ← 基础知识（项目无关）
│   ├── platform/          ← C# 与 .NET
│   ├── framework/         ← Avalonia 框架
│   ├── patterns/          ← 架构模式
│   ├── techniques/        ← 开发技巧
│   ├── packaging/         ← 打包发布
│   ├── troubleshooting/   ← 排障
│   ├── environment/       ← 环境配置
│   └── appendix/          ← 附录
└── projects/              ← 项目专题
    └── readstorm/         ← ReadStorm 项目
```

---

*[查看变更日志](CHANGELOG.md)*
