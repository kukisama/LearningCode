# Markdown 渲染自研

[返回首页](../../README.md) · 所属项目：[译见 Pro](README.md)

---

## 说白了是什么问题

项目里的聊天对话需要渲染 Markdown 格式的 AI 回复（代码块、数学公式、表格、Mermaid 图表等）。一开始用的是现成的 `Markdown.Avalonia` 组件，后来发现它有几个根本性问题无法解决，最终自己写了一套 2666 行的渲染引擎替代。

不是为了造轮子而造轮子——官方组件确实有"决定性问题"没法绕过，不换就意味着功能做不了。

---

## 为什么弃用 Markdown.Avalonia

`Markdown.Avalonia`（v11.0.2）仍保留在项目中，用于渲染关于页面和帮助文档等简单场景。但在聊天场景下有 7 个致命缺陷：

| 问题 | 表现 | 影响 |
|------|------|------|
| **样式绑定死板** | 字体大小只能通过 ScaleTransform 缩放 | 代码块和正文字号无法独立调整 |
| **无代码行号** | 代码高亮没有行号支持 | 技术类对话体验差 |
| **无 LaTeX** | 不支持数学公式渲染 | AI 返回公式时显示原始文本 |
| **无 Mermaid** | 不支持图表 | 流程图显示为代码文本 |
| **无图片嵌入** | `![](url)` 不会加载远程图片 | AI 返回的图片不显示 |
| **无跨块选中** | 不能跨段落连续选中文字 | 复制内容极不方便 |
| **无流式适配** | 不支持逐字增量渲染 | AI 流式回复闪烁或卡顿 |

---

## 自研方案

### 架构

所有代码在 `Controls/Markdown/` 目录下，8 个文件 2666 行：

| 文件 | 行数 | 职责 |
|------|------|------|
| `MarkdownRenderer.cs` | 1350 | 核心引擎：AST → Avalonia 控件树 |
| `CodeHighlighter.cs` | 414 | 代码语法高亮（支持行号） |
| `SelectionManager.cs` | 327 | 跨块文本选中 |
| `SmoothStreamingAnimator.cs` | 183 | 流式逐字动画（60fps） |
| `DialogExporter.cs` | 151 | 对话导出 |
| `DialogSearchEngine.cs` | 145 | 对话内搜索 |
| `MarkdownTheme.cs` | 50 | 主题 Token |
| `IDialogMessage.cs` | 46 | 解耦接口 |

### 技术选型

- 解析层用 **Markdig**（成熟的 .NET Markdown AST 库），不自己写解析器
- 渲染层自研：遍历 AST 为每种 Block/Inline 生成 Avalonia 控件
- LaTeX 通过 `.UseMathematics()` 扩展识别 `MathInline`/`MathBlock` 节点
- Mermaid 走浏览器渲染：生成临时 HTML 文件，`Process.Start` 打开

### 关键技术细节

#### MathBlock 的 switch 顺序

`MathBlock` 继承自 `CodeBlock`。在 switch 语句里必须先匹配 `MathBlock` 再匹配 `FencedCodeBlock`，否则公式被当作代码块。这个坑没有任何文档提过。

#### 流式渲染（SmoothStreamingAnimator）

从 80ms 节流改为字符级队列 + 60fps DispatcherTimer 逐字追加：
- 效果是打字机式流畅动画，类似 ChatGPT 网页版
- Animator 是一次性的，每次新流式会话前必须 Reset
- 实现了 `IDisposable`，会话结束时释放定时器
- 推理文本（Reasoning）仍用旧的 80ms 节流

#### 跨块选中

每个段落是独立的 `TextBlock` 控件。`SelectionManager` 实现像网页一样跨段落连续选中：
- 监听 Pointer 事件，记录起止位置对应的 Block index + 字符 offset
- 范围内所有 Block 加选中高亮
- 复制时拼接所有选中 Block 的文本

### 模块化设计

- `IDialogMessage` 接口解耦消息数据和 ViewModel
- `DialogExporter` 和 `DialogSearchEngine` 只依赖 `IDialogMessage`
- 整个模块可独立提取为 DLL

---

## 经验总结

1. **能用现成组件就用**，但要在项目早期验证能否覆盖所有核心需求
2. **解析和渲染分层**：用 Markdig 做解析，自研只做渲染
3. **AST 类型的继承关系要注意**：隐含关系会导致 switch 分发出错
4. **流式渲染不是小事**：从节流到逐字动画，体验差距巨大
5. **跨控件文本选中是大坑**：桌面 UI 框架普遍不支持，必须自己实现
6. **提前考虑模块边界**：用接口解耦，未来拆分成本低

---

[返回首页](../../README.md) · 上一篇：[配置中心演进](config-center-evolution.md) · 下一篇：[CrashLogger 崩溃诊断](crash-logger.md)
