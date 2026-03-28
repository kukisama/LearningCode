# 编译与部署问题

[返回首页](../../README.md) · 所属分类：[故障排查](.)

---

## .NET SDK 未找到

### 现象
```
error: SDK 'Microsoft.NET.Sdk' not found
```

### 解决
1. `dotnet --list-sdks` 确认安装
2. 从 https://dotnet.microsoft.com/download 下载对应版本
3. 确认 `PATH` 包含 dotnet 路径

---

## NuGet 包恢复失败

### 现象
```
error NU1301: Unable to load the service index for source https://api.nuget.org/v3/index.json
```

### 解决

1. 检查网络连接
2. 使用镜像源（创建 `nuget.config`）：
   ```xml
   <configuration>
       <packageSources>
           <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
           <add key="huaweicloud"
                value="https://repo.huaweicloud.com/repository/nuget/v3/index.json" />
       </packageSources>
   </configuration>
   ```
3. 清理缓存：`dotnet nuget locals all --clear && dotnet restore`

---

## Android 编译速度优化

1. **快速验证编译**（不嵌入程序集）：
   ```bash
   dotnet build src/MyApp.Android -p:EmbedAssembliesIntoApk=false
   ```
2. **增量编译**：不清理直接编译
3. **减少构建范围**：只编译改动的项目

> ⚠️ `EmbedAssembliesIntoApk=false` 构建的 APK 不能在真机运行。

---

## 目标框架版本问题

```
error NETSDK1045: The current .NET SDK does not support targeting .NET 10.0.
```

确保安装了对应版本的 SDK：`dotnet --list-sdks`

---

## Android 工作负载缺失

```
error NETSDK1147: To build this project, the .NET Android workload must be installed.
```

```bash
dotnet workload install android
dotnet workload list
```

---

## 发布配置问题

确认使用正确的发布模式：

```bash
# FDD（推荐，包小）
dotnet publish -c Release --no-self-contained

# SCD（包大，但不需要预装 Runtime）
dotnet publish -c Release --self-contained
```

---

## 依赖冲突

```bash
# 检查过期包
dotnet list package --outdated
```

在 `.csproj` 中指定明确的版本号解决冲突。

---

## 多平台交叉编译

```bash
# 在 Linux 上构建 Windows 版本
dotnet publish -r win-x64 -c Release --no-self-contained

# 在 Windows 上构建 Linux 版本
dotnet publish -r linux-x64 -c Release --no-self-contained
```

---

## 小结

编译与部署问题的排查步骤：

1. 确认 SDK 版本和工作负载
2. 确认 NuGet 包可正常恢复
3. 区分 Debug 和 Release 配置
4. 区分 FDD 和 SCD 发布模式
5. 注意 Android 编译的特殊要求

---

[返回首页](../../README.md)
