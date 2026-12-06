# Telegram for Android · 未混淆构建（Unminified Build）

[![Build Telegram APK](https://github.com/ZZPBY/telegram-android-unminified-build/actions/workflows/build-apk.yml/badge.svg)](https://github.com/ZZPBY/telegram-android-unminified-build/actions/workflows/build-apk.yml)

> 🔓 无混淆（R8 / ProGuard 全关） · 🔄 自动跟随官方上游 · 📦 仅 arm64-v8a · ⚠️ 非官方

本仓库是 [TelegramMessenger/Telegram-Android](https://github.com/TelegramMessenger/Telegram-Android)
的构建型 fork。**源码与上游保持一致**，这里只额外做两件事：

1. 用 GitHub Actions 自动跟随上游更新；
2. 以**未混淆（unminified）**的方式重新编译，并发布 APK。

---

## 这个仓库的意义

官方发布的 APK 会经过 R8（ProGuard）混淆与优化：类名、方法名、字段名被重写，代码被内联/裁剪，
资源被压缩。这带来两个直接后果：

- **逆向分析困难**：反编译出来的全是 `a.a.a`，崩溃堆栈、日志、反射调用很难对应回源码；
- **审计、教学、二次开发困难**：想对照源码看一段实现，混淆后几乎不可读。

本仓库在 CI 构建时用临时 Gradle init 脚本，把 application 模块所有 buildType 的
`minifyEnabled` / `shrinkResources` 全部关掉（**不改上游源码**），产出的 APK 与源码一一对应，适合：

- 安全审计 / 隐私行为核对；
- 崩溃堆栈与源码对照、issue 复现；
- 学习 Telegram Android 客户端实现；
- 作为二次开发、插件/工具开发的基线。

> ⚠️ 未混淆的包体积更大、运行性能略低于官方包。**它是给分析 / 调试 / 研究用的，不是「官方精简版」或性能版。**

## 与官方 APK 的对比

| 项目 | 官方 APK | 本仓库 APK |
|---|---|---|
| 混淆（R8 / ProGuard） | 开启 | **关闭** |
| 资源收缩 | 开启 | **关闭** |
| 类名 / 方法名 | 被重写 | 与源码一致 |
| ABI | 4 个（armeabi-v7a / arm64-v8a / x86 / x86_64） | **仅 arm64-v8a** |
| 签名 | Telegram 官方密钥 | 仓库内 `release.keystore`（官方示例 key） |
| 版本号 | 官方发布 | 跟随上游 `gradle.properties` |
| 包名 | `org.telegram.messenger` / `.web` | 相同 |

## 自动更新与发布

工作流：[`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml)

```
每 3 小时（UTC 23 */3 * * *）
  └─ 读取上游 TelegramMessenger/Telegram-Android 的 master tip
      └─ merge-upstream 同步本 fork（merge_type=none 表示上游无新提交）
          └─ 版本守卫：该版本 Release 是否已含 3 个 APK + latest.json
              ├─ 已完整 → 跳过
              └─ 未发布 → 构建 → 发布 Release
```

- 发布 tag：`v{APP_VERSION_NAME}.{APP_VERSION_CODE}`，例如 `v13.4.4.7407`；
- 发布内容：主版 / web 版 / 华为版 APK + 客户端更新清单 `latest.json`；
- 同步冲突（409）时自动流程会失败并等待人工处理，不会用旧代码构建；
- 也可以手动触发：Actions → **Build Telegram APK** → Run workflow。

## 构建形态

| 项目 | 值 |
|---|---|
| 混淆 | 关闭（R8 / ProGuard 全关，资源收缩同时关闭） |
| ABI | `arm64-v8a` |
| 签名 | 仓库内 [`TMessagesProj/config/release.keystore`](TMessagesProj/config/release.keystore)，别名 `androidkey` |
| 压缩优化 | 关闭（未裁剪资源） |
| 版本 | 取上游 `gradle.properties` 的 `APP_VERSION_NAME` / `APP_VERSION_CODE` |
| 产物 | `telegram-{版本}-{versionCode}-arm64.apk`、`-web.apk`、`-huawei.apk`、`latest.json` |

> 签名用的是官方仓库自带的示例 keystore（上游 README 中说明为 reproducible build 用的 dummy key），
> **不是** Telegram 官方发布签名，因此：与官方版签名不同，覆盖安装官方版会失败（需先卸载）；
> 本仓库各版本之间签名一致，可原地升级。

## 签名信息（APK 签名）

本仓库的 APK 使用 **Telegram 官方源码仓库自带的示例 keystore** 签名：
`TMessagesProj/config/release.keystore`（上游 README 说明它是 reproducible build 用的 dummy key），
**不是** Telegram 官方发布签名。

| 项目 | 值 |
|---|---|
| keystore 文件 | [`TMessagesProj/config/release.keystore`](TMessagesProj/config/release.keystore)（2623 字节） |
| keystore SHA-256 | `BA3AF4E036610BBA45715B16C3FBF1EFDDFBD5731C5F5EB0BFBEEA18996D3E9C` |
| Store 密码 | `android`（`gradle.properties` 的 `RELEASE_STORE_PASSWORD`） |
| Key 别名 | `androidkey`（`RELEASE_KEY_ALIAS`） |
| Key 密码 | `android`（`RELEASE_KEY_PASSWORD`） |
| 密钥算法 | RSA 2048 / SHA256withRSA |
| 证书 DN | `CN=Android Developer, OU=Telegram, O=Telegram, L=Unknown, ST=Unknown, C=Unknown` |
| 证书 SHA-256 | `A0:8D:7D:C3:23:DD:F7:1E:F3:20:19:44:39:7E:0D:3C:CE:7D:40:84:72:63:E1:1F:32:8B:68:BB:E1:92:29:AB` |
| APK 签名方案 | v1（JAR）+ v2（APK Signature Scheme v2） |

签名配置在三个 app 模块（`TMessagesProj_App` / `TMessagesProj_AppStandalone` /
`TMessagesProj_AppHuawei`）的 `build.gradle` 中：

```groovy
signingConfigs {
    release {
        storeFile file("../TMessagesProj/config/release.keystore")
        storePassword RELEASE_STORE_PASSWORD
        keyAlias RELEASE_KEY_ALIAS
        keyPassword RELEASE_KEY_PASSWORD
    }
}
```

### 如何校验

```bash
# 1) 校验 APK 的签名证书：应输出 A0:8D:7D:C3:…:29:AB
apksigner verify --print-certs telegram-13.4.4-7407-arm64.apk

# 2) 校验仓库内 keystore 的证书：应与上面一致
keytool -list -v -keystore TMessagesProj/config/release.keystore -storepass android
```

### 说明与注意事项

- 该 keystore 与上游仓库中的文件**逐字节一致**（SHA-256 相同），本仓库没有改动过它；
- 它是官方公开的示例密钥（口令也公开写在 `gradle.properties` 里），**任何人都可以用它签名**。
  它只能保证「本仓库构建出的包签名一致、彼此可覆盖升级」，**不能证明来自 Telegram 官方**，
  请勿用它冒充官方客户端；
- 与官方 APK 签名不同，因此不能覆盖安装官方版（需先卸载）；本仓库各版本之间可以原地升级；
- 如果要换成自己的私有 keystore：替换 `TMessagesProj/config/release.keystore`，并同步修改
  `gradle.properties` 里的三个口令（或改为 Actions Secrets 注入）。注意：**签名一变，
  已发布版本就无法覆盖升级**，用户需要卸载重装。

## 下载

- Releases 页面：<https://github.com/ZZPBY/telegram-android-unminified-build/releases>
- 最新版清单：<https://github.com/ZZPBY/telegram-android-unminified-build/releases/latest/download/latest.json>

| 渠道 | 包名 | 说明 |
|---|---|---|
| 主版 | `org.telegram.messenger` | 常规版本 |
| web 版 | `org.telegram.messenger.web` | 独立包名，可与主版共存 |
| 华为版 | `org.telegram.messenger` | HMS 渠道，与主版同包名、互相覆盖 |

每个 Release 的正文里都附有各 APK 的 **SHA-256**，下载后可校验：

```bash
sha256sum telegram-13.4.4-7407-arm64.apk
# Windows: certutil -hashfile telegram-13.4.4-7407-arm64.apk SHA256
```

`latest.json` 字段（供客户端更新检查使用）：

```json
{
  "version": "13.4.4",
  "version_code": 7407,
  "abi": "arm64-v8a",
  "apks": [
    { "label": "主版 (13.4.4-7407-arm64)", "url": "…/telegram-13.4.4-7407-arm64.apk", "sha256": "…" }
  ]
}
```

## 仓库与上游的关系

本仓库与上游相比，**只多两个文件**，其余源码完全一致（可在每次同步后自行核对）：

```
.github/workflows/build-apk.yml   # 自动同步上游 + 无混淆构建 + 发布
README.md                         # 本说明
```

- 上游：<https://github.com/TelegramMessenger/Telegram-Android>
- 同步方式：GitHub 官方的 fork 同步接口（`merge-upstream`），每次上游发版后自动合并；
- 本仓库不修改任何客户端源码、资源或构建脚本，构建参数全部通过 CI 临时注入；
- 源码相关问题请提交到上游仓库。

## 如何验证构建可信

1. Release 正文记录了构建所用的 commit，可与上游提交对照；
2. 工作流文件公开可查，构建命令就是仓库里的 Gradle 任务；
3. 每个 APK 提供 SHA-256，Actions 的 Job Summary 里也有同一份校验值；
4. 本仓库相对上游只增加上述两个文件，`git diff` 一眼可见。

## 常见问题

**Q：为什么提示「应用未安装 / 签名不一致」？**
A：本构建使用官方示例 keystore 签名，与官方 APK 签名不同。安装前需先卸载官方版；本仓库的版本之间可以互相覆盖升级。

**Q：为什么包这么大？**
A：关闭了 R8 的代码/资源裁剪，类名与方法名完整保留，体积自然比官方包大。

**Q：支持 32 位或 x86 设备吗？**
A：目前只构建 `arm64-v8a`。

**Q：会不会被加入恶意代码？**
A：源码与上游一致，只在 CI 里关闭混淆并指定 ABI，可自行对比；发布说明里附有源码 commit。

## 免责声明

- 本项目为**非官方**构建，与 Telegram Messenger LLP 无任何关联；
- 签名使用官方仓库自带的示例 keystore，请勿用它冒充官方客户端；
- 请遵守 [Telegram API Terms of Service](https://core.telegram.org/api/terms)；
- 使用本仓库产物造成的任何问题由使用者自行承担。

## 许可

上游代码以 **GPL-2.0** 发布，见 [LICENSE](LICENSE)。本仓库新增的工作流与文档同样遵循该许可。
