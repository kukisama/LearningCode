# ReadStorm 项目专题

[返回首页](../../README.md)

---

ReadStorm 是一个基于 .NET + Avalonia 的跨平台阅读应用，支持 Windows、Linux、macOS 桌面端和 Android 移动端。

本目录收录与 ReadStorm 项目直接相关的设计决策、领域建模、规则引擎等专题内容。通用技术知识请参阅 [基础知识](../../foundation/) 部分。

---

## 文档索引

| 文档 | 说明 |
|------|------|
| [项目结构](project-structure.md) | 解决方案分层、各层职责与引用关系 |
| [领域建模](domain-modeling.md) | 核心实体（图书、章节、书源规则）及关系 |
| [设计决策](design-decisions.md) | 技术选型理由、架构取舍与踩坑记录 |
| [规则引擎](rules-engine.md) | JSON 书源规则的设计与解析流程 |
| [CI/CD 流水线](ci-cd-pipeline.md) | GitHub Actions 自动构建与发布 |
| [排障手册](troubleshooting.md) | ReadStorm 特有的问题与解决方案 |

---

## 快速了解

```
ReadStorm/
├── src/
│   ├── ReadStorm.Domain/          ← 领域层（核心模型）
│   ├── ReadStorm.Application/     ← 应用层（接口定义）
│   ├── ReadStorm.Infrastructure/  ← 基础设施层（具体实现）
│   ├── ReadStorm.Desktop/         ← 桌面端 UI
│   └── ReadStorm.Android/         ← Android 端 UI
├── tests/ReadStorm.Tests/         ← 单元测试
└── scripts/                       ← 开发脚本
```

---

[返回首页](../../README.md) · 下一篇：[项目结构](project-structure.md)
