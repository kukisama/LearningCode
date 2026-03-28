# 跨平台 UI 框架对比

[返回首页](../../README.md) · 所属分类：[框架知识](.)

---

## 方案总览

| 方案 | 语言 | 平台覆盖 | UI 一致性 | 性能 | 生态成熟度 |
|------|------|----------|-----------|------|-----------|
| **Avalonia** | C# | Win/Linux/Mac/Android/iOS | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| .NET MAUI | C# | Win/Mac/Android/iOS | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| Electron | JS/TS | Win/Linux/Mac | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| Flutter | Dart | 全平台 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Qt | C++ | 全平台 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Kotlin Multiplatform | Kotlin | Android/iOS/Desktop | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |

---

## 详细对比分析

### Avalonia vs .NET MAUI

| 维度 | Avalonia | .NET MAUI |
|------|----------|-----------|
| **渲染方式** | Skia 自绘（像素级一致） | 原生控件包装 |
| **Linux 支持** | ✅ 完整支持 | ❌ 不支持 |
| **UI 一致性** | 各平台完全一致 | 各平台外观不同 |
| **学习曲线** | WPF 开发者友好 | Xamarin.Forms 迁移 |
| **社区活跃度** | 快速增长 | 微软官方维护 |

### Avalonia vs Electron

| 维度 | Avalonia | Electron |
|------|----------|----------|
| **内存占用** | 低（~50MB） | 高（~200MB+） |
| **启动速度** | 快 | 慢（加载 Chromium） |
| **安装包大小** | 小（FDD ~15MB） | 大（~100MB+） |
| **技术栈** | C# | JavaScript/HTML/CSS |
| **原生能力** | 直接调用 .NET API | 通过 Node.js 桥接 |

### Avalonia vs Flutter

| 维度 | Avalonia | Flutter |
|------|----------|---------|
| **语言** | C#（.NET 生态） | Dart（独立生态） |
| **桌面支持** | 成熟 | 逐渐完善 |
| **热重载** | Avalonia Preview | 原生支持 |
| **包管理** | NuGet | pub.dev |
| **学习成本** | C# 开发者友好 | 需学 Dart |

---

## 选型建议

| 场景 | 推荐方案 |
|------|----------|
| C# 团队 + 全平台桌面应用 | **Avalonia** |
| C# 团队 + 仅移动端 | .NET MAUI |
| Web 团队 + 桌面应用 | Electron |
| 新团队 + 全平台 | Flutter |
| 高性能 + 全平台 | Qt (C++) |
| Android 原生体验 | Kotlin |

---

## 小结

- 没有完美的跨平台方案，只有最适合的
- Avalonia 适合 C# 团队 + 追求 UI 一致性 + 需要 Linux 的场景

---

[返回首页](../../README.md)
