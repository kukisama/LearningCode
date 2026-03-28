# 配置中心演进

[返回首页](../../README.md) · 所属项目：[译见 Pro](README.md)

---

## 说白了是什么问题

配置中心经历了三个版本的设计：最初的模态对话框 → 瀑布流 ScrollSpy → 分区独立 Section。每一版都比上一版好，但每次推翻重来都有成本。

瀑布流不是坏设计——最初提出这个方向是对的，它把配置从模态对话框解放出来了。但实际落地后发现在我们的场景下不够稳定，最终改成了"一个配置一块"的 Section 模式。

核心教训：**配置系统的设计等级往往被低估。它不只是 "做个设置页面"，而是关系到整个应用的数据流和状态管理。**

---

## 三个阶段

### 第一版：模态对话框（最初）

```
ConfigCenterView.axaml     → 621 行 XAML
ConfigCenterView.axaml.cs  → 1,317 行 code-behind
```

9 个 Tab 页塞在一个模态对话框里。

**问题**：
- **模态阻断**：打开设置后无法操作其他任何功能
- **代码全在 code-behind**：1,317 行事件驱动代码，没有 ViewModel
- **三套 AI 终结点冗余**：文字、图片、视频各维护一套 Endpoint+Key+Auth
- **保存操作语义混乱**：用户必须手动点"保存"按钮，忘了点就丢了
- **无法测试**：所有逻辑绑在 UI 控件上

### 第二版：瀑布流 ScrollSpy（3.4~3.7）

把对话框改成侧栏内嵌页面，左侧 12 项锚点导航，右侧瀑布流滚动所有配置区域。

**做对的地方**：
- 不再遮挡主界面
- 引入了 ViewModel 分层
- 统一了 AiEndpoint 模型（一个终结点对象替代三套冗余配置）
- 引入了 ModelCapability 位标记

**遇到的问题**：
- 瀑布流在配置项多时**滚动体验差**——12 个分区纵向排列，到底部要滚很远
- **锚点跳转不稳**——配置区域内容动态加载时高度会变
- **全部一次性加载**——即使只改一个分区，打开设置页所有分区都要初始化
- **保存时机不明确**——整页保存还是分区保存？

### 第三版：分区独立 Section（当前）

每个配置分区是独立的 `SectionViewModel`，各管各的。

```
SettingsViewModel（壳层，260 行左右）
├── SubscriptionSectionVM（订阅鉴权）
├── RecordingSectionVM（录音存储）
├── AiBaseSectionVM（AI 基础配置）
├── InputRecognitionSectionVM（输入识别）
├── SubtitleSectionVM（字幕文本）
├── InsightSectionVM（洞察）
├── ReviewSectionVM（复盘）
├── VideoGenSectionVM（Media Studio）
└── ...
```

**改进点**：
- 点击左侧导航直接切到对应 Section，不用滚
- 每个 Section **独立加载、独立验证、独立保存**
- 自动保存（500ms debounce）
- Section 之间互不影响
- 壳层只做路由和组合

**删掉了旧代码**：总共删了 1,938 行。

---

## 几个关键设计决策

### 自动保存 vs 手动保存

最终选了 **500ms debounce 自动保存**。

理由：
- 用户不用记"改完要点保存"
- 避免了"改了忘保存然后崩溃丢失配置"的场景
- 500ms 的延迟足够过滤连续输入

代价：
- 验证逻辑必须即时、轻量
- 部分配置可能需要额外确认

### 统一 AiEndpoint 模型

```
旧：TextEndpoint + ImageEndpoint + VideoEndpoint（各有 Key+Auth）
新：AiEndpoint (url, key, auth, capabilities: Text|Image|Video)
```

配置量从 9 个字段降到 3 个。

### ScrollSpy 不是错误的方向

瀑布流在我们这里效果不佳，主要是因为：
1. 12 个完全不相关的分区强行排成一个瀑布流，信息密度太高
2. 动态高度内容导致锚点定位困难
3. Avalonia 的 `BringIntoView()` 对已在视口内的元素不起作用

如果配置项更同质（比如都是简单的 Key-Value），瀑布流可能效果会好。

---

## 教训总结

1. **配置系统的复杂度跟功能数量正相关**——要在项目中期就规划配置架构
2. **自动保存胜过手动保存**——500ms debounce 自动保存是个好平衡点
3. **分区独立 > 整页统一**——每个配置分区独立验证、独立保存更可靠
4. **模态对话框对配置页不合适**——配置经常需要对照主界面查看效果
5. **设计模式没有绝对好坏，合不合适看场景**

---

[返回首页](../../README.md) · 上一篇：[皇帝类拆分](god-class.md) · 下一篇：[Markdown 渲染自研](markdown-rendering.md)
