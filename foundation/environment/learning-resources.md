# 学习资源与方法

[返回首页](../../README.md) · 所属分类：[环境与资源](.)

---

## 学习路线图

```
第一阶段：基础入门（1-2 周）
├── C# 基础语法
├── .NET CLI 基本操作
└── 简单控制台应用

第二阶段：框架学习（2-3 周）
├── Avalonia AXAML 基础
├── MVVM 模式理解
└── 简单桌面应用

第三阶段：项目实战（3-4 周）
├── 阅读现有项目源码
├── 理解清洁架构
└── 尝试添加新功能

第四阶段：进阶提升（持续）
├── 性能优化
├── 跨平台适配
└── CI/CD 自动化
```

---

## 官方文档

### C# 和 .NET

| 资源 | 链接 |
|------|------|
| C# 官方文档 | https://learn.microsoft.com/dotnet/csharp/ |
| .NET 文档 | https://learn.microsoft.com/dotnet/ |
| .NET API 浏览器 | https://learn.microsoft.com/dotnet/api/ |

### Avalonia

| 资源 | 链接 |
|------|------|
| Avalonia 官方文档 | https://docs.avaloniaui.net/ |
| Avalonia GitHub | https://github.com/AvaloniaUI/Avalonia |
| Avalonia 示例库 | https://github.com/AvaloniaUI/Avalonia.Samples |

### 相关框架

| 资源 | 链接 |
|------|------|
| CommunityToolkit.Mvvm | https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/ |
| AngleSharp | https://anglesharp.github.io/ |
| Semi.Avalonia | https://github.com/irihitech/Semi.Avalonia |

---

## 学习方法

### 1. 读源码的正确姿势

推荐按清洁架构的层次顺序阅读：

```
1. Domain 层    → 了解数据模型（最简单、无依赖）
2. Application  → 了解接口定义（知道系统能做什么）
3. ViewModel    → 了解业务流程（UI 和逻辑的桥梁）
4. View         → 了解界面实现（AXAML 怎么写）
5. Infra        → 了解具体实现（怎么存储、怎么网络请求）
```

### 2. 搜索问题的技巧

- **GitHub Issues**：搜索相关框架的 Issue
- **Stack Overflow**：标签 `[avaloniaui]` 或 `[c#]`
- **Avalonia 社区**：Telegram / Discord
- **NuGet**：https://www.nuget.org/

---

## 推荐书籍

| 书名 | 适合阶段 |
|------|----------|
| 《C# in Depth》 | 进阶 |
| 《CLR via C#》 | 高级 |
| 《Clean Architecture》 | 架构 |
| 《Head First Design Patterns》 | 入门 |

---

## 常见学习误区

| 误区 | 正确做法 |
|------|----------|
| 试图一次学完所有内容 | 按功能模块逐步深入 |
| 只看文档不写代码 | 每学一个概念就动手实验 |
| 从零开始造轮子 | 先读现有项目的代码 |
| 忽视架构只关注语法 | 了解清洁架构等设计原则 |

---

[返回首页](../../README.md)
