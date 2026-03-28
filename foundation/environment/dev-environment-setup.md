# 开发环境配置

[返回首页](../../README.md) · 所属分类：[环境与资源](.)

---

## 必需工具

### 1. .NET SDK

下载地址：https://dotnet.microsoft.com/download

```bash
dotnet --version    # 确认版本
dotnet --list-sdks  # 查看已安装的 SDK
```

> ⚠️ 确保安装的是 **SDK** 而非仅 Runtime。SDK 包含编译工具。

### 2. IDE / 编辑器

| IDE | 平台 | 特点 | 推荐指数 |
|-----|------|------|---------|
| **JetBrains Rider** | 全平台 | AXAML 预览、强大重构 | ⭐⭐⭐⭐⭐ |
| **Visual Studio 2022** | Windows | 官方支持、调试强大 | ⭐⭐⭐⭐ |
| **VS Code** | 全平台 | 轻量、需装插件 | ⭐⭐⭐ |

**VS Code 推荐插件**：
- C# (ms-dotnettools.csharp)
- C# Dev Kit (ms-dotnettools.csdevkit)
- Avalonia for VSCode (avaloniateam.vscode-avalonia)

### 3. Git

```bash
git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

---

## Android 开发（可选）

### Android 工作负载

```bash
dotnet workload install android
```

### JDK 17

```bash
java -version
# openjdk 17.x.x
```

### Android SDK 组件

- Android SDK Build-Tools
- Android SDK Platform
- Android SDK Platform-Tools

---

## 常用 .NET CLI 命令

| 命令 | 用途 |
|------|------|
| `dotnet restore` | 恢复 NuGet 包 |
| `dotnet build` | 编译项目 |
| `dotnet run` | 编译并运行 |
| `dotnet test` | 运行测试 |
| `dotnet publish` | 发布（打包） |
| `dotnet clean` | 清理编译输出 |
| `dotnet --info` | 显示 SDK 和运行时信息 |

---

## 环境变量（可选）

```bash
# Linux/macOS
export DOTNET_ROOT=$HOME/.dotnet
export PATH=$PATH:$DOTNET_ROOT

# Windows PowerShell
$env:DOTNET_ROOT = "$env:LOCALAPPDATA\dotnet"
```

---

## 小结

最小化开发环境：

- [x] .NET SDK
- [x] IDE（推荐 Rider 或 VS）
- [x] Git
- [ ] Android SDK（可选）
- [ ] JDK 17（可选）

---

[返回首页](../../README.md)
