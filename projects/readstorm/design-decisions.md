# ReadStorm 设计决策与取舍

[返回首页](../../README.md) · 所属项目：[ReadStorm](.)

---

## 概述

每个设计决策都是一次取舍。本文记录 ReadStorm 开发过程中的关键决策、背后的考量以及踩过的坑。

---

## 决策 1：为什么用 Avalonia 而非 MAUI

### 背景

ReadStorm 需要同时支持 Windows、Linux、macOS 桌面端和 Android 移动端。

### 选项

- **MAUI**：微软官方跨平台 UI 框架
- **Avalonia**：社区驱动的跨平台 UI 框架

### 决策：选择 Avalonia

1. **Linux 支持**：MAUI 不支持 Linux 桌面，ReadStorm 需要
2. **UI 一致性**：Avalonia 的 Skia 渲染保证各平台 UI 完全一致
3. **WPF 经验迁移**：团队有 WPF 背景，Avalonia 的 AXAML 几乎兼容
4. **社区活跃**：Avalonia 社区响应快，版本迭代稳定

### 代价

- Avalonia 在 Android 上的文本渲染依赖 Skia，不加载系统 emoji 字体
- 需要用 PathIcon + StreamGeometry 替代 Unicode 图标
- 部分 Avalonia 特有的 API 需要学习

> 详见 [UI 渲染问题排障](../../foundation/troubleshooting/ui-rendering-issues.md)

---

## 决策 2：FDD vs SCD 发布模式

### 背景

.NET 应用有两种发布模式：

- **FDD**（Framework-Dependent Deployment）：依赖用户已安装的 .NET Runtime
- **SCD**（Self-Contained Deployment）：打包 Runtime，不需要用户安装

### 决策：选择 FDD

1. **安装包小**：FDD 约 15MB，SCD 约 80MB+
2. **更新灵活**：Runtime 安全补丁不需要重新发布应用
3. **运行前提**：在 RELEASE_NOTES.md 中明确告知用户安装 .NET 10 Runtime

### 代价

- 用户需要额外安装 .NET 10 Runtime
- 首次使用门槛略高

> 详见 [桌面端打包](../../foundation/packaging/desktop-packaging.md)

---

## 决策 3：规则引擎 vs 硬编码爬虫

### 背景

ReadStorm 需要从多个网站搜索和下载图书内容。

### 选项

- **硬编码**：每个网站写一个专门的爬虫类
- **规则引擎**：通过 JSON 规则描述网站结构，通用引擎解析执行

### 决策：选择规则引擎

1. **可扩展**：添加新书源只需新增 JSON 规则文件，不需要写代码
2. **可维护**：网站结构变化时修改 JSON，不需要重新编译
3. **用户可配**：用户可以自己编写和分享规则

### 代价

- 规则引擎的通用性有限，复杂网站可能需要特殊处理
- JSON 规则的调试比代码调试困难
- 需要提供规则编辑器辅助编写

> 详见 [规则引擎设计](rules-engine.md)

---

## 决策 4：SQLite vs 文件存储

### 背景

需要持久化存储图书数据、章节内容、阅读状态。

### 决策：SQLite + JSON 文件混合

- **SQLite**：存储图书和章节数据（结构化、查询需求高）
- **JSON 文件**：存储应用设置和书架状态（简单配置）

### 理由

1. SQLite 是嵌入式数据库，不需要独立服务
2. 支持 SQL 查询，适合章节管理
3. 跨平台兼容性好
4. JSON 文件适合简单配置，人类可读

---

## 决策 5：下载任务并发策略

### 背景

用户可能同时下载多本书，每本书有几百个章节。

### 决策：同书源串行、跨书源并行

```
书源A的任务: ──────────────────────→（串行队列）
书源B的任务: ──────────────────────→（串行队列）
书源C的任务: ──────────────────────→（串行队列）
            ↑↑↑ 三个书源并行执行 ↑↑↑
```

### 理由

1. **避免被封**：同一书源并发太多会被服务器封禁
2. **资源友好**：串行减少网络连接消耗
3. **跨源高效**：不同书源之间互不影响

---

## 决策 6：双轨 Android 策略

### 背景

Android 适配有两条路线。

### 决策：同时维护两套

1. **Avalonia Android**（`src/ReadStorm.Android/`）：代码复用率高
2. **原生 Kotlin**（`pureopus/`）：原生体验最佳

### 理由

- Avalonia Android 共享 ~90% 代码，开发效率高
- 原生 Kotlin 作为性能基准和体验对照
- 验证两种技术路线的可行性

### 代价

- 需要维护两套代码
- Kotlin 版本功能可能滞后

---

## 小结

- 每个设计决策都有明确的理由和已知的代价
- 实际开发中遇到的坑是最宝贵的经验
- 好的架构不是一蹴而就的，而是在不断迭代中演进的

> 踩坑详情参见 [排障手册](troubleshooting.md)

---

[返回首页](../../README.md) · 上一篇：[领域建模](domain-modeling.md) · 下一篇：[规则引擎](rules-engine.md)
