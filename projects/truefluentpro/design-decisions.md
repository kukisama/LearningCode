# 译见 Pro 设计决策与取舍

[返回首页](../../README.md) · 所属项目：[译见 Pro](.)

---

## 概述

每个设计决策都是一次取舍。本文记录译见 Pro 开发过程中的关键决策、背后的考量以及踩过的坑。各决策对应的深度复盘见同目录下的「经验」系列文档。

---

## 决策 1：单项目 MVVM vs 多项目 Clean Architecture

### 背景

ReadStorm 严格遵循 Clean Architecture 拆成了 5 个项目（Domain / Application / Infrastructure / Desktop / Android）。译见 Pro 需要决定是否跟进。

### 决策：选择单项目 MVVM

1. **团队规模**：个人/小团队开发，多项目带来的隔离收益不明显，反而增加项目间引用管理成本
2. **迭代速度**：功能变化快，跨项目重构（移动文件、改命名空间）比单项目内移动目录慢得多
3. **外部服务依赖重**：项目核心价值在 Azure Speech + AI 服务的集成，而非领域逻辑的纯净性
4. **后期可拆**：目录结构按职责划分清楚，未来需要时可以渐进拆分

### 代价

- 没有编译级别的层间依赖约束，全靠约定（View 不直接引用 Service，Model 不碰 Singleton）
- 偶尔有"抄近道"的诱惑——直接在 View code-behind 里调 Service

### 经验

对于个人项目或小团队，单项目 + 清晰目录 > 多项目 + 完美分层。架构的目的是降低维护成本，如果多项目本身成了维护负担，就本末倒置了。

---

## 决策 2：渐进式 DI vs 一步到位

### 背景

项目起步时完全没有 DI，所有 Service 都是 `new` 出来或者用静态单例。

### 决策：渐进引入 DI

| 阶段 | 做法 |
|------|------|
| 早期 | 无 DI，手动 new、静态单例（`PathManager.Instance`、`AppLogService.Instance`） |
| 中期 | 引入 `Microsoft.Extensions.DependencyInjection`，核心 Service 注册接口 |
| 当前 | 新 Service 必须先定义接口再实现，注册到 `App.axaml.cs`；旧的静态单例保留 |

### 理由

1. 一步到位重构所有静态单例为 DI 注入的代价太高，且很多调用点在 UI 事件处理中
2. 渐进迁移：新写的先按 DI 模式，旧的遇到改动时再迁移
3. `CrashLogger` 保持静态类是有意为之——崩溃记录器不能依赖 DI 容器（容器本身可能已崩溃）

### 代价

- 代码中混合了两种风格：DI 注入 vs 静态单例
- `App.Services.GetRequiredService<T>()` 作为 Service Locator 偶尔出现在不该出现的地方

---

## 决策 3：Avalonia + FluentAvaloniaUI

### 背景

与 ReadStorm 一样选择了 Avalonia，但额外引入了 FluentAvaloniaUI。

### 决策：Avalonia 11.3 + FluentAvaloniaUI 2.5

1. **跨平台潜力**：虽然当前主力 Windows，但代码按跨平台组织，macOS 支持通过条件编译保留
2. **WPF 经验迁移**：团队有 WPF 背景，Avalonia AXAML 几乎兼容
3. **FluentAvaloniaUI**：提供 Windows 11 风格的现成控件（NavigationView、FAComboBox 等），省去大量样式工作
4. **Skia 渲染一致性**：确保各平台 UI 完全一致

### 代价

- Avalonia 的 ScrollViewer、GridSplitter、ComboBox 等控件有一些与 WPF 不同的行为坑（详见 [UI 设计演进](ui-design-evolution.md)）
- FluentAvaloniaUI 的更新节奏有时滞后于 Avalonia 主版本

---

## 决策 4：自研 Markdown 渲染 vs 用现成组件

### 背景

聊天对话需要渲染 AI 回复的 Markdown（代码块、LaTeX、Mermaid、流式逐字动画等）。

### 决策：用 Markdig 解析 + 自研渲染

- 保留 `Markdown.Avalonia` 用于简单场景（关于/帮助页面）
- 聊天场景用自研的 2666 行渲染引擎

### 理由

`Markdown.Avalonia` 有 7 个致命缺陷无法绕过：无代码行号、无 LaTeX、无 Mermaid、无图片加载、无跨块选中、无流式适配、样式绑定死板。

### 做法

- 解析层用 **Markdig**（成熟的 .NET Markdown AST 库），不自己写解析器
- 渲染层自研：遍历 AST 为每种 Block/Inline 生成 Avalonia 控件
- 模块化设计：`IDialogMessage` 接口解耦，整个模块可独立提取为 DLL

> 详见 [Markdown 渲染自研](markdown-rendering.md)

---

## 决策 5：JSON 文件 → SQLite 存储迁移

### 背景

早期用 JSON 文件存所有数据。数据量增长后出现性能退化、并发冲突、查询低效等问题。

### 决策：迁移到 SQLite

- 10 张表、20 个新文件、7 个实施阶段
- 接口先行（`IChatRepository` 等），ViewModel 只依赖接口
- 旧数据自动迁移，用户无感

### 教训

数据存储方案要在项目早期就认真选。JSON 文件看似简单，后期迁移成本远超想象。

> 详见 [SQLite 数据存储迁移](sqlite-migration.md)

---

## 决策 6：终结点档案库（Endpoint Profile）

### 背景

需要对接多个 AI 服务商（Azure OpenAI、OpenAI、APIM 网关、第三方兼容 API），URL/认证/能力各不相同。

### 决策：声明式 JSON 档案 + "二权分立"

1. 每种接入形态一个 JSON 档案，代码只读档案执行
2. 三层分离：平台默认值 → 厂商包覆盖 → 运行时代码（只解析不兜底）
3. `ModelCapability` 位标记表达多能力组合

### 核心原则

**代码不猜默认值**。Profile 没配某个 URL → 直接报错告诉用户"缺少配置"，而不是代码偷偷补一个可能错的值。

> 详见 [APIM 与多厂商终结点](apim-endpoint-management.md)

---

## 决策 7：配置自动保存 vs 手动保存

### 决策：500ms debounce 自动保存

用户修改后 500ms 内无新修改则自动保存。每个 Section 独立验证、独立保存。

### 理由

1. 用户不用记得点"保存"
2. 避免"改了忘保存 → 崩溃 → 丢配置"
3. 500ms 延迟足够过滤连续输入

### 代价

验证逻辑必须即时、轻量，不能跑耗时校验。

> 详见 [配置中心演进](config-center-evolution.md)

---

## 决策 8：工作台统一布局

### 背景

早期 UI 是"每个功能一个独立布局"，切换功能时用户要重新适应空间。

### 决策：统一工作台骨架

```
左侧：工作区轨道（72-88px）—— 切换工作模式
中部：主舞台（62-70%）—— 核心内容
右侧：上下文面板（30-38%）—— 辅助信息
底部：任务托盘 —— 后台任务状态
```

所有功能模块共享这个骨架，用户的空间认知不需要反复重建。

### 核心教训

**先定信息架构，再润 UI 皮肤。** 微调样式不如重新定义工作台的信息结构。

> 详见 [UI 设计演进](ui-design-evolution.md)

---

## 决策 9：CrashLogger 零依赖设计

### 决策：纯静态类，318 行，不依赖任何第三方日志框架

### 理由

崩溃往往发生在环境异常时，依赖越少越可靠。面包屑用 `[Conditional("DEBUG")]` 标记，Release 版零开销。

### 投入产出

一次性投入不到一天，整个项目生命周期持续受益。

> 详见 [CrashLogger 崩溃诊断](crash-logger.md)

---

## 决策 10：音频采集策略选择 vs 完整 AEC

### 背景

回环+麦克风混合采集模式下，扬声器外放的声音会被麦克风再次采集到。

### 决策：短期策略选择 + 用户引导，中期分轨录制

不急于做完整 AEC（回声消除），因为前提条件（参考信号、帧对齐、分轨）尚不具备。先用最简单的方案（引导用户选择合适的采集模式），再渐进建设分轨录制基础设施。

### 核心教训

**"加个算法就能解决"往往是幻觉。** 先做基础设施（分轨），再做算法（AEC）。

> 详见 [音频回音与双轨录制](audio-echo-dual-track.md)

---

[返回首页](../../README.md) · 上一篇：[领域建模](domain-modeling.md) · 下一篇：[排障手册](troubleshooting.md)
