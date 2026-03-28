# 测试策略

[返回首页](../../README.md) · 所属分类：[架构模式](.)

---

## 测试原则

### 1. ProjectReference 直接引用

测试项目通过 `ProjectReference` 直接引用主项目代码，而不是复制代码：

```xml
<ItemGroup>
    <ProjectReference Include="../../src/MyApp.Domain/MyApp.Domain.csproj" />
    <ProjectReference Include="../../src/MyApp.Application/MyApp.Application.csproj" />
    <ProjectReference Include="../../src/MyApp.Infrastructure/MyApp.Infrastructure.csproj" />
</ItemGroup>
```

### 2. 测试目标

测试的目标是 **回归保护**，不追求 100% 覆盖率。

---

## 测试分类

| 类型 | 说明 | 示例 |
|------|------|------|
| **单元测试** | 测试单个类或方法 | 数据转换、规则解析 |
| **集成测试** | 测试多个组件协作 | 搜索流程、数据库操作 |

---

## 测试框架

| 包 | 用途 |
|----|------|
| xUnit | 测试框架核心 |
| Microsoft.NET.Test.Sdk | 测试运行器 |
| xunit.runner.visualstudio | IDE 集成 |

---

## 测试覆盖的层次

```
┌─────────────────────────────────────┐
│           可测试区域                 │
├─────────────────────────────────────┤
│ ✅ Domain 层       ← 纯逻辑，最易测 │
│ ✅ Application 层  ← 接口定义       │
│ ✅ Infrastructure  ← 需 Mock 或轻量集成│
│ ⚠️ ViewModel 层   ← 需注入依赖     │
│ ❌ View 层         ← UI 测试困难    │
└─────────────────────────────────────┘
```

### 推荐测试重点

1. **Domain 模型**：数据验证、状态转换
2. **Infrastructure 服务**：规则解析、URL 处理、数据访问
3. **ViewModel 逻辑**：业务流程、状态管理

---

## 运行测试

```bash
# 运行所有测试
dotnet test tests/MyApp.Tests/MyApp.Tests.csproj

# 详细输出
dotnet test tests/MyApp.Tests -v detailed

# 运行特定测试
dotnet test tests/MyApp.Tests --filter "FullyQualifiedName~RuleLoader"

# 带代码覆盖率
dotnet test tests/MyApp.Tests --collect:"XPlat Code Coverage"
```

---

## 测试命名约定

```
[被测方法]_[场景]_[期望结果]
```

示例：

```csharp
public class UrlResolverTests
{
    [Fact]
    public void ResolveUrl_AbsoluteUrl_ReturnsUnchanged() { ... }

    [Fact]
    public void ResolveUrl_RelativePath_CombinesWithBase() { ... }

    [Fact]
    public void ResolveUrl_FileProtocol_ReturnsOriginal() { ... }
}
```

---

## 小结

- 使用 xUnit 作为测试框架
- ProjectReference 确保测试的是真实编译代码
- 测试重点是 Domain 和 Infrastructure 层
- 目标是回归保护，不追求 100% 覆盖率

> 💡 具体如何编写测试用例，参见 [编写测试用例](../techniques/writing-tests.md)

---

[返回首页](../../README.md)
