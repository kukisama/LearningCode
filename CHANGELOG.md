# 变更日志

> 本文件记录 learning 目录下知识库内容的所有变更

[← 返回首页](README.md)

---

## 2026-03-28

### 新增项目专题：译见 Pro（TrueFluentPro）

新增与 ReadStorm 平级的第二个项目专题，收录译见 Pro 的项目概览、架构分析与实战经验教训。

**新增文件（12 个）**：

`projects/truefluentpro/`（4 个核心文档）：
- `README.md` — 项目概览、技术栈、功能模块、与 ReadStorm 对比
- `project-structure.md` — 单项目 MVVM 架构、目录布局、DI 注册策略
- `domain-modeling.md` — 核心实体（AiEndpoint、SpeechResource、MediaGenSession 等）
- `design-decisions.md` — 10 个关键技术决策（单项目 vs Clean Architecture、渐进式 DI、自研 Markdown 等）
- `troubleshooting.md` — 6 类常见问题排障（UI 渲染、Markdown、SQLite、音频、终结点、构建）

同目录下 8 个经验教训专题：
- `god-class.md` — 皇帝类拆分实战（3738→2349 行的渐进拆分过程）
- `config-center-evolution.md` — 配置中心三版演进（模态对话框→瀑布流→分区 Section）
- `markdown-rendering.md` — 自研 2666 行 Markdown 渲染引擎的决策与实现
- `crash-logger.md` — 318 行崩溃黑匣子的零依赖设计
- `audio-echo-dual-track.md` — 回音消除的真实前提与分轨录制方案
- `apim-endpoint-management.md` — 终结点档案库与"二权分立"配置分层
- `sqlite-migration.md` — JSON 文件→SQLite 的 7 阶段迁移实战
- `ui-design-evolution.md` — 工作台思维的形成与 Avalonia 布局踩坑

**README.md 更新**：首页新增译见 Pro 项目专题索引表。

---

## 2026-02-27

### 知识库重构：从项目手册到通用知识库

将原 "ReadStorm 学习手册" 重构为 "C# 编程点滴" 通用知识库。

**结构变更**：
- 原 9 个顺序编号目录（01-introduction ~ 09-appendix，32 个文件）→ 新的二分结构
- `foundation/`（8 个子目录，25 个文件）：项目无关的通用技术知识
- `projects/readstorm/`（7 个文件）：ReadStorm 项目专有内容

**foundation/ 分类**：
- `platform/`（5 文件）：C# 语言与 .NET 平台
- `framework/`（4 文件）：Avalonia UI 框架
- `patterns/`（3 文件）：架构模式（Clean Architecture、MVVM、测试策略）
- `techniques/`（4 文件）：开发技巧（SQLite、HTTP、跨平台、测试编写）
- `packaging/`（2 文件）：桌面端与 Android 打包
- `troubleshooting/`（3 文件）：通用排障
- `environment/`（2 文件）：开发环境与学习资源
- `appendix/`（2 文件）：术语表与参考链接

**projects/readstorm/ 内容**：
- 项目结构、领域建模、设计决策、规则引擎、CI/CD、排障手册

**内容调整**：
- 通用文件去除了 ReadStorm 特定引用，改为通用化描述
- 项目文件保留完整的项目特定内容
- 所有文件导航链接更新为新结构路径
- README.md 重写为知识库首页

---

## 2026-02-26

### 初始版本发布

- ✅ 创建完整的学习手册目录结构
- ✅ 第一部分：入门基础（4 章）
  - C# 与 .NET 平台概述
  - Avalonia UI 框架介绍
  - 同类技术方案对比
  - 学习资源与方法
- ✅ 第二部分：环境搭建（3 章）
  - 开发环境配置
  - 项目结构解析
  - 编译与运行
- ✅ 第三部分：C# 语言特性（4 章）
  - 核心语言特性
  - 异步编程模式
  - LINQ 与集合操作
  - 依赖注入
- ✅ 第四部分：架构与设计（4 章）
  - 清洁架构详解
  - MVVM 模式实践
  - 领域建模
  - 设计决策与取舍
- ✅ 第五部分：核心开发实战（6 章）
  - Avalonia UI 开发
  - ViewModel 与数据绑定
  - SQLite 数据访问
  - HTTP 请求与 HTML 解析
  - 规则引擎设计
  - 跨平台适配
- ✅ 第六部分：打包与发布（3 章）
  - 桌面端打包
  - Android 端打包
  - CI/CD 流水线
- ✅ 第七部分：测试（2 章）
  - 测试策略
  - 编写测试用例
- ✅ 第八部分：故障排查（4 章）
  - 常见问题总览
  - Android 特有问题
  - 编译与部署问题
  - UI 渲染问题
- ✅ 附录（2 章）
  - 术语表
  - 参考链接
- ✅ 变更日志
- ✅ 全部章节间相对链接互联互通
