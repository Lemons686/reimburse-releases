# 报销整合 · 公开更新源

本仓库只存放 **报销整合（Android）** 的已签名安装包、更新清单和校验信息，不放源码、签名密钥或私有凭据。源码保留在私有仓库 `Lemons686/reimburse`。

## 给 App 用的地址

App 会按顺序尝试下面这些地址，任意一个成功即可：

- GitHub API 原始内容（主）：`https://api.github.com/repos/Lemons686/reimburse-releases/contents/update.json?ref=main`
- jsDelivr Fastly：`https://fastly.jsdelivr.net/gh/Lemons686/reimburse-releases@main/update.json`
- jsDelivr Gcore：`https://gcore.jsdelivr.net/gh/Lemons686/reimburse-releases@main/update.json`
- 官方 raw / cdn 兜底：`https://raw.githubusercontent.com/Lemons686/reimburse-releases/main/update.json`、`https://cdn.jsdelivr.net/gh/Lemons686/reimburse-releases@main/update.json`

`apkUrl` 当前指向 GitHub API 原始内容（地址带 `&v=版本标识` 绕过缓存），`apkUrlAlt` 指向 jsDelivr Gcore 节点。请求 GitHub API 时必须带 `Accept: application/vnd.github.raw+json`（App 已处理）。实测在当前网络下 raw.githubusercontent.com 与 cdn.jsdelivr.net 会被重置，所以不作为首选。APK 文件名带内容哈希前 8 位（例如 `reimburse-2.5.0-a9fdf5ba.apk`），保证 CDN 不会把旧构建缓存当成新版本。

App 启动时会静默检查一次；也可以在「设置 → 软件更新」里点「检查更新」。

## update.json 字段

| 字段 | 含义 |
| --- | --- |
| `versionCode` | 整数，必须大于手机上当前安装版本的 versionCode 才会更新（2.5.0 = 20500） |
| `versionName` | 展示给用户的版本名 |
| `apkUrl` | 新 APK 的 HTTPS 下载地址，仅允许 GitHub / jsDelivr 域名；建议优先填实测可用的 gcore/fastly 节点 |
| `apkUrlAlt` | 可选备用地址，主地址下载失败时自动重试；建议填 GitHub API contents 原始内容地址 |
| `sha256` | APK 的 SHA-256（小写十六进制），App 下载后会校验，不一致直接丢弃 |
| `size` | APK 字节数，用于下载进度与完整性检查 |
| `publishedAt` | 发布日期 |
| `notes` | 更新说明字符串数组，显示在 App 的更新卡片里 |

## 每次发新版的流程

1. 在私有源码仓库升 `version.txt`，重新构建并签名 APK（包名 `com.dsh.reimburse`，沿用同一个签名密钥）。
2. 把新的 APK 放到本仓库，文件名带版本号和内容哈希前 8 位，例如 `reimburse-2.5.1-<sha256前8位>.apk`，不要复用旧文件名。
3. 更新 `update.json`：`versionCode`、`versionName`、`apkUrl`（GitHub API 原始内容，带 `&v=<哈希前8位>`）、`apkUrlAlt`（Gcore jsDelivr）、`sha256`、`size`、`publishedAt`、`notes`。
4. 提交并推送本仓库。旧版 App 下次检查时会发现新版本并提示下载安装。

App 不会静默安装：下载校验通过后由 Android 系统安装器弹窗，用户点「安装」才会覆盖升级；首次需要允许「安装未知应用」。报销数据和设置保留在手机本地，升级不会清空。

## 当前版本

- **`2.5.3-test`（versionCode 20503，修复验证版，当前 `update.json` 指向它）**：安装包 `reimburse-2.5.3-test-8b0d066e.apk`，SHA-256 `8b0d066e791c70f16e51ed5b5bd7259e70ad0c1de813fa21c97031c6c7013011`。用于从已修复的 2.5.2-test 验证完整更新链路：检测新版 → 更新说明弹窗 → 下载校验 → 立即安装。**v2.5.1 的更新器自身有误删安装包的 bug，无法通过在线更新修复，必须先手动安装下面这个修复版。**
- **`2.5.2-test`（versionCode 20502，修复版，手动安装引导包）**：安装包 `reimburse-2.5.2-test-fb47849d.apk`，SHA-256 `fb47849d5dfd6a9d3f3b87da07970c3e16896c3383f43781d802449ec41a85e7`。此版修复了下载完成后清理旧包时误删刚下载安装包的问题。仍在 v2.5.1 的手机请直接手动安装这个包（同签名可覆盖，数据保留）；装好后打开 App 即会检测到线上更高的 2.5.3-test。
- `2.5.0`（versionCode 20500）：首个带应用内更新器的版本，安装包 `reimburse-2.5.0-a9fdf5ba.apk`，SHA-256 `a9fdf5bac5b6e7ad9eee263d3fc29846e7a6468ab7559ecd6d9499f987adf709`。保留作回退，其更新器也有误删 bug，不要再用于验证。
