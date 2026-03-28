# Android 端打包

[返回首页](../../README.md) · 所属分类：[打包发布](.)

---

## 前提条件

1. **.NET SDK** + Android 工作负载：
   ```bash
   dotnet workload install android
   ```
2. **JDK 17**：`java -version`
3. **Android SDK**：通过 Android Studio 或命令行工具安装

---

## 编译 APK

### Debug 编译

```bash
# 标准编译
dotnet build src/MyApp.Android/MyApp.Android.csproj -c Debug

# 快速验证编译（不嵌入程序集，不可在真机运行）
dotnet build src/MyApp.Android/MyApp.Android.csproj \
    --no-restore -p:EmbedAssembliesIntoApk=false
```

> ⚠️ **关键坑点**：Debug 模式联调时 **必须** 设置 `EmbedAssembliesIntoApk=true`，否则真机启动会报 "No assemblies found" 并崩溃。`false` 只用于快速检查编译是否通过。

### Release 编译

```bash
dotnet publish src/MyApp.Android/MyApp.Android.csproj -c Release -o publish/android
```

---

## APK 签名

```bash
# 生成签名密钥（首次）
keytool -genkey -v -keystore myapp.keystore \
    -keyalg RSA -keysize 2048 -validity 10000 -alias myapp
```

在 `.csproj` 中配置：

```xml
<AndroidKeyStore>True</AndroidKeyStore>
<AndroidSigningKeyStore>myapp.keystore</AndroidSigningKeyStore>
<AndroidSigningKeyAlias>myapp</AndroidSigningKeyAlias>
```

---

## 安装到设备

```bash
adb devices           # 确认设备连接
adb install -r path/to/myapp.apk
adb shell am start -n com.myapp/.MainActivity
```

---

## Android 特有配置

### AndroidManifest.xml

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
                 android:maxSdkVersion="28" />
```

### 存储策略

- Android 29+（Scoped Storage）：使用 `GetExternalFilesDir`，无需权限
- 不使用 `MANAGE_EXTERNAL_STORAGE`，避免审核问题

---

## 小结

- Android APK 通过 `dotnet publish` 构建
- Debug 联调必须 `EmbedAssembliesIntoApk=true`
- 正式发布需要签名
- 注意 Scoped Storage 权限收紧

---

[返回首页](../../README.md)
