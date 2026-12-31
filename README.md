# 报销整合 · 公开更新源

本仓库只存放 **报销整合（Android）** 的已签名安装包、更新清单和校验信息，不放源码、签名密钥或私有凭据。源码保留在私有仓库 `Lemons686/reimburse`。

## 给 App 用的地址

App 会按顺序尝试下面这些地址，任意一个成功即可：

- GitHub API 原始内容（主）：`https://api.github.com/repos/Lemons686/reimburse-releases/contents/update.json?ref=main`
- jsDelivr Fastly：`https://fastly.jsdelivr.net/gh/Lemons686/reimburse-releases@main/update.json`
- jsDelivr Gcore：`https://gcore.jsdelivr.net/gh/Lemons686/reimburse-releases@main/update.json`
- 官方 raw / cdn 兜底：`https://raw.githubusercontent.com/Lemons686/reimburse-releases/main/update.json`、`https://cdn.jsdelivr.net/gh/Lemons686/reimburse-releases@main/update.json`

`apkUrl` / `apkUrlAlt` 当前分别指向 jsDelivr Gcore 节点和 GitHub API 原始内容。请求 GitHub API 时必须带 `Accept: application/vnd.github.raw+json`（App 已处理）。实测在当前网络下 raw.githubusercontent.com 与 cdn.jsdelivr.net 会被重置，所以不作为首选。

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
2. 把新的 APK 放到本仓库，文件名带版本号，例如 `reimburse-2.5.1.apk`。
3. 更新 `update.json`：`versionCode`、`versionName`、`apkUrl`、`apkUrlAlt`、`sha256`、`size`、`publishedAt`、`notes`。
4. 提交并推送本仓库。旧版 App 下次检查时会发现新版本并提示下载安装。

App 不会静默安装：下载校验通过后由 Android 系统安装器弹窗，用户点「安装」才会覆盖升级；首次需要允许「安装未知应用」。报销数据和设置保留在手机本地，升级不会清空。

## 当前版本

- `2.5.0`（versionCode 20500）：首个带应用内更新器的版本。需要先手动安装一次，之后才能通过 App 检查更新。
