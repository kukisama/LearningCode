# 皇帝类（God Class）问题

[返回首页](../../README.md) · 所属项目：[译见 Pro](README.md)

---

## 说白了是什么问题

项目做到一定规模后，有几个文件变得巨大无比：BatchProcessingViewModel 最高到 3738 行，SpeechTranslationService 1255 行，SettingsViewModel 1265 行。这些文件什么都管，改一处牵动全身，AI 辅助写代码也容易往里面继续堆。

这不是一开始就能完全避免的——早期功能少、赶进度，塞一个文件里最快。但一旦过了某个临界点，维护成本就会急剧上升：改个小功能要读几千行代码找上下文，合并冲突频繁，测试无从下手。

核心教训：**不需要在项目初期就过度设计，但项目做到一定体量前一定要及时拆分，否则后期花的时间远超早期省的时间。**

---

## 我们遇到的情况

### 三大皇帝类

| 文件 | 峰值行数 | 职责范围 |
|------|---------|---------|
| `BatchProcessingViewModel` | 3738 行 | 批量翻译的文件管理、队列调度、进度追踪、错误处理、UI 状态、结果展示 |
| `SpeechTranslationService` | 1255 行 | 语音识别配置、音频采集、实时翻译、VAD 静音检测、会话管理、音频录制 |
| `SettingsViewModel` | 1265 行 | 9 个配置分区的所有验证逻辑、保存逻辑、UI 交互、导入导出 |

### 为什么会变这么大

1. **增量开发的自然结果**：每次加新功能，最快的做法就是在现有 ViewModel 里加几个属性和方法
2. **AI 辅助编码的副作用**：AI 生成代码时倾向于在已有类里追加，不会主动建议拆分
3. **缺少明确的拆分标准**：没有规定"超过多少行就必须拆"的团队约定
4. **怕拆了出 bug**：越大越不敢动，形成恶性循环

### 带来的具体痛点

- **改动风险高**：改 BatchProcessingViewModel 的文件过滤逻辑时，可能意外影响进度追踪
- **代码导航困难**：3000+ 行的文件，找一个方法要反复搜索
- **AI 上下文窗口不够**：把整个文件喂给 AI 时经常超 token 限制，只能看一部分，改出来容易跟已有逻辑冲突
- **多人协作冲突**：如果有多人，同时改同一个大文件的不同部分，merge 冲突是家常便饭

---

## 怎么拆的

### SpeechTranslationService 第一刀

**拆分思路**：按职责边界提取独立的 Service 类

```
SpeechTranslationService (1255行)
├── 拆出 → AudioCaptureService（音频采集、设备管理）
├── 拆出 → VadService（静音检测逻辑）
├── 拆出 → SessionManagerService（会话生命周期）
└── 保留 → SpeechTranslationService（核心翻译编排）
```

**拆分原则**：
1. 每个新类只做一件事
2. 通过构造函数注入依赖，不用全局单例传递
3. 原有单元测试（如果有）不能因拆分而失败
4. 渐进式：先拆最独立的部分，验证没问题再继续

### SettingsViewModel 的拆分

拆成了 8 个 Section ViewModel，每个分区独立管理自己的验证和保存：

```
SettingsViewModel (1265行)
├── 拆出 → SubscriptionSectionVM（订阅鉴权）
├── 拆出 → RecordingSectionVM（录音存储）
├── 拆出 → AiBaseSectionVM（AI 基础配置）
├── 拆出 → InputRecognitionSectionVM（输入识别）
├── 拆出 → SubtitleSectionVM（字幕文本）
├── 拆出 → InsightSectionVM（洞察）
├── 拆出 → ReviewSectionVM（复盘）
├── 拆出 → VideoGenSectionVM（Media Studio）
└── 保留 → SettingsViewModel（壳层，组合各 Section）
```

### BatchProcessingViewModel 还没完全拆

到 2026-03 仍有 2349 行，已缩减但仍偏大。计划继续拆出：
- 文件队列管理（FileQueueManager）
- 翻译任务调度（TranslationTaskScheduler）
- 结果聚合与导出（ResultAggregator）

---

## 避坑建议

### 什么时候该拆

- 文件超过 **500-800 行**时就该警觉
- 一个类有 **3 个以上不同职责**时必须拆
- 添加新功能时发现要看大量不相关代码才能改动时

### 怎么拆不出错

1. **先画职责边界图**：把当前类的方法按"做什么"分组，找到自然的切割线
2. **从最独立的开始**：先拆那些跟其他部分耦合最少的部分
3. **保持旧接口不变**：拆出去的类通过原类的代理方法调用，外部使用方不需要修改
4. **每拆一步都编译验证**：不要一口气拆完再验证

### AI 辅助开发时的特别注意

- AI 不会主动建议拆分，需要人来判断
- 给 AI 写代码前，先在 prompt 里说清楚"这个功能应该放在新类里"
- 定期做代码审查，专门检查文件行数增长趋势
- 项目指令文件（copilot-instructions.md）里可以加规则："新功能不允许追加到超过 800 行的文件"

---

## 一句话总结

皇帝类好比滚雪球——前期省事，后期的拆分成本可能是当初写到正确位置的 5-10 倍。在项目规模变大之前，一定要建立拆分习惯和行数警戒线。

---

[返回首页](../../README.md) · 上一篇：[排障手册](troubleshooting.md) · 下一篇：[配置中心演进](config-center-evolution.md)
