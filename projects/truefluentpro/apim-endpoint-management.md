# APIM 与多厂商终结点管理

[返回首页](../../README.md) · 所属项目：[译见 Pro](README.md)

---

## 说白了是什么问题

项目要对接多个 AI 服务商（Azure OpenAI、直连 OpenAI、各种兼容 API、自建 APIM 网关），每家的 URL 格式、认证方式、API 版本、能力范围都不一样。一开始用 `if/else` 硬判断，后来引入了"终结点档案库"（Endpoint Profile），再后来发现还需要"二权分立"来彻底厘清职责。

---

## 问题的演进

### 阶段一：硬编码

终结点类型判断散落在 4+ 个 Service 里：AiEndpoint、AiInsightService、AiMediaServiceBase、EndpointProfileUrlBuilder。认证逻辑散落、URL 候选硬编码、API 版本无单一来源。

### 阶段二：终结点档案库（Endpoint Profile）

**核心理念：不按厂商名分，按接入形态分。** 每种接入形态一个 JSON 档案：

```json
{
  "profileKey": "apim-gateway",
  "displayName": "APIM 网关",
  "endpointType": "AzureOpenAI",
  "auth": { "mode": "ApiKey", "headerName": "api-key" },
  "text": { "primaryUrl": "/deployments/{deployment}/chat/completions" },
  "capabilities": { "text": true, "image": true, "video": false }
}
```

### 阶段三："二权分立"

| 层级 | 职责 | 特征 |
|------|------|------|
| **平台默认值** | 每种 EndpointType 的标准配置 | 精准无 fallback |
| **厂商包覆盖** | 特定厂商的差异化 | 显式 override |
| **运行时代码** | 读取 + 合并 + 执行 | **只解析不兜底** |

重点：**代码不再"聪明地猜"**。三层都没配 → 直接报错，而不是代码偷偷补默认值。

---

## 实际踩的坑

### APIM "碰巧能用"的陷阱

配置看起来对了，实际是 APIM 外层隐式继承了正确配置。换环境就不行了。**配置要显式，不依赖隐式继承。**

### 图片编辑路由不走 deployment

图片编辑 URL 解析只检查 `EditPrimaryUrl` 等来源，**不走** `/deployments/{deployment}/images/...`。而图片生成走 deployment 路由。这种不对称行为不看源码想不到。

### 语音资源的特殊性

最初想把语音也塞进 Endpoint Profile 体系，后来发现行不通。**接入方式本质不同的服务不要强行统一抽象。**

---

## 关键设计决策

- **ModelCapability 位标记**：`Text=1, Image=2, Video=4`，一个终结点支持多种能力
- **统一 AiEndpoint**：一个对象替代三套冗余配置
- **Profile allow/deny/inherit**：精确控制厂商能用什么

---

## 给类似项目的建议

1. **从第一个第三方 API 接入开始就抽象**
2. **配置走声明式（JSON），不走代码判断**
3. **"二权分立"思想通用**：平台默认 → 场景覆盖 → 运行时执行
4. **代码不要"好心猜默认值"**
5. **接入方式本质不同的服务不要强行统一抽象**

---

[返回首页](../../README.md) · 上一篇：[音频回音与双轨录制](audio-echo-dual-track.md) · 下一篇：[SQLite 存储迁移](sqlite-migration.md)
