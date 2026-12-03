# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.1.3**

- [下载最新版 HongguoTV-2.1.3.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.1.3/HongguoTV-2.1.3.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

## 播放体验与启动优化

- 新增第一层剧种切换，支持推荐、真人剧、漫剧、AI剧左右切换，优先播放各剧种首部，其余内容后台补齐。
- 优化启动预热与播放地址缓存，覆盖首集、下一集及附近剧集，减少切剧、切标签和连续播放时的解析等待。
- 优化切剧调度，首部优先响应，后台错峰补齐候选池，快速切换剧种更加跟手。
- 修复 APK 覆盖更新后旧 JS 运行状态残留的问题，更新后自动重启进程，减少播放、剧场及推荐流持续缓冲。
- 优化弹幕预加载缓冲，提前准备后续弹幕，改善连续播放时的弹幕衔接。

## 导航与个性化

- 新增导航布局管理，支持调整导航顺序、设置页面显隐及添加电视应用直达入口。
- 优化应用选择列表，完善电视应用识别与直达操作。
- 首页信标新增操作设置，可选择开启推荐放映或查看链路状态。
- 优化导航次序调整，支持抓起、移动、放下操作，改善焦点跟随与返回体验。
- 优化导航焦点边界，修复设置页面调整次序时焦点异常及切换闪退问题。

## 播放与设置

- 优化播放页弹幕设置面板，支持播放过程中直接调整弹幕帧率和重复弹幕合并。
- 优化弹幕设置交互与预加载策略，减少连续播放时的弹幕断续。
- 优化播放第一层与完整控制层的切换，自动连播下一集时自动进入完整控制层。
- 修复接口版本更新检查可能获取 CDN 旧缓存的问题，提高更新检查的准确性。
<!-- END APP: hongguoTV -->

<!-- BEGIN APP: redguo -->
### 红果剧场

当前版本：**1.0.2**（内部版本 `2026112201`）

- [下载 32 位安装包 RedGuo-1.0.2-v7a.apk](https://github.com/xycvip/AppDownload/releases/download/redguo-v1.0.2-2026112201/RedGuo-1.0.2-v7a.apk)
- [下载 64 位安装包 RedGuo-1.0.2-v8a.apk](https://github.com/xycvip/AppDownload/releases/download/redguo-v1.0.2-2026112201/RedGuo-1.0.2-v8a.apk)
- [应用内更新清单 update.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/redguo/update.json)
- [红果剧场全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/redguo)

**本次更新说明**

- 修复连续切换几集后必然卡住转圈、返回后重新点开也无法播放的问题：被取消的请求会一直占着网络限流名额不放，名额占满后所有请求排队直到超时；现在取消时立即释放名额，前台排队加了上限，排队超时也会自动重试，不再出现「一直转圈」。
- 修复切集时偶发「Unexpected runtime error」导致备用预热失效、连播不无感的问题：两路播放器统一缓冲参数，不再在切集时翻转内核内部状态。
- 取消双播放器的内存限制：是否预热只由「预开下一集」开关决定，内存紧张的设备也能无感切集。
- 精简为仅安卓版本：移除 iOS / Windows / macOS 平台代码与桌面专属功能（桌面小窗、老板键、窗口置顶、窗口全屏等），安装包只含 ARM 架构，不再提供 x86 模拟器架构与 32+64 整合包。
- 播放调试日记区分音频与视频轨道：AAC 音频走软解属正常现象，不再误读成视频掉软解。
<!-- END APP: redguo -->

## 仓库用途

AppDownload 是应用发布与下载分发仓库，不是 Android 源代码仓库。应用源码、开发过程和功能实现请以对应的源码项目为准。

### 应用目录

- `hongguoTV/`：红果 TV（HongguoTV）Android APK 发布文件与应用内更新清单。
- `redguo/`：红果剧场（RedGuo）Android APK 发布文件与应用内更新清单。

### 下载与更新

1. 普通用户可通过上方最新版 APK 链接下载安装。
2. 应用内更新功能读取固定地址的 `hongguoTV/latest.json`，获取版本信息和下载地址。
3. 历史版本及对应发布说明可在 [Releases](https://github.com/xycvip/AppDownload/releases) 页面查看。

### 分发规则

- APK 文件名包含版本号，每个应用只保留当前最新 APK。
- 每个应用使用固定的 `latest.json` 更新清单地址，避免应用内更新地址频繁变化。
- APK、更新清单及本说明由对应应用源码仓库的 GitHub Actions 自动更新。
- 本仓库不存放签名私钥、密码或访问令牌。

## Repository Information

- Repository: `xycvip/AppDownload`
- Project: Third-party HongguoTV Android APK downloads and updates
- Distribution: GitHub Releases and GitHub Raw
- Manifest: `hongguoTV/latest.json`

如需反馈下载或更新问题，请通过本仓库的 Issues 提交，并注明设备型号、Android 版本和遇到的问题。

<!-- HONGGUOTV_STATS_START -->
## 红果TV统计

**累计下载：3,618 次** · **最新版本：红果TV正式版 2.1.2**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.1.2 | 261 |
| 红果TV正式版 2.1.1 | 146 |
| 红果TV正式版 2.1.0 | 325 |
| 红果TV正式版 2.0.3 | 97 |
| 红果TV正式版 2.0.2 | 90 |
| 红果TV正式版 2.0.1 | 61 |
| 红果TV正式版 2.0.0 | 120 |
| 红果TV正式版 1.1.50 | 290 |
| 红果TV正式版 1.1.49 | 809 |
| 红果TV正式版 1.1.48 | 46 |
| 红果TV正式版 1.1.47 | 347 |
| 红果TV正式版 1.1.46 | 234 |
| 红果TV正式版 1.1.45 | 87 |
| 红果TV正式版 1.1.44 | 9 |
| 红果TV正式版 1.1.43 | 41 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
