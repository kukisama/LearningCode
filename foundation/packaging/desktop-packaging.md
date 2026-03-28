# 桌面端打包

[返回首页](../../README.md) · 所属分类：[打包发布](.)

---

## 发布模式

.NET 桌面应用有两种发布模式：

### FDD vs SCD 对比

| 维度 | FDD（依赖框架部署） | SCD（自包含部署） |
|------|:---:|:---:|
| 安装包大小 | ~15MB | ~80MB+ |
| 需要预装 Runtime | ✅ 需要 | ❌ 不需要 |
| Runtime 安全更新 | 自动获取 | 需重新发布 |
| 启动速度 | 快 | 快 |

---

## dotnet publish 命令

### 各平台发布

```bash
# Windows x64
dotnet publish src/MyApp.Desktop/MyApp.Desktop.csproj \
    -c Release -r win-x64 --no-self-contained -o publish/win-x64

# Windows ARM64
dotnet publish src/MyApp.Desktop/MyApp.Desktop.csproj \
    -c Release -r win-arm64 --no-self-contained -o publish/win-arm64

# Linux x64
dotnet publish src/MyApp.Desktop/MyApp.Desktop.csproj \
    -c Release -r linux-x64 --no-self-contained -o publish/linux-x64

# macOS ARM64
dotnet publish src/MyApp.Desktop/MyApp.Desktop.csproj \
    -c Release -r osx-arm64 --no-self-contained -o publish/osx-arm64
```

---

## 发布参数说明

| 参数 | 说明 |
|------|------|
| `-c Release` | Release 配置（优化代码） |
| `-r win-x64` | 目标运行时标识符（RID） |
| `--no-self-contained` | FDD 模式 |
| `-o publish/win-x64` | 输出目录 |
| `-p:PublishSingleFile=true` | 单文件发布（可选） |
| `-p:PublishTrimmed=true` | 裁剪未使用的代码（慎用） |

### 可用的 RID

| RID | 平台 |
|-----|------|
| `win-x64` | Windows 64位 |
| `win-arm64` | Windows ARM |
| `linux-x64` | Linux 64位 |
| `osx-arm64` | macOS Apple Silicon |

---

## 打包为 ZIP 分发

```bash
cd publish/win-x64
zip -r ../../MyApp-win-x64.zip .
```

---

## 小结

- 桌面端可选 FDD 或 SCD 模式发布
- `dotnet publish` 命令支持多平台交叉编译
- 发布后打包为 ZIP 分发
- FDD 模式需用户预装 .NET Runtime

---

[返回首页](../../README.md)
