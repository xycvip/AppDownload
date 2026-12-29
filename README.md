# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.3.3**

- [下载最新版 HongguoTV-2.3.3.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.3.3/HongguoTV-2.3.3.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

> **设备身份提示：** 当首页信标显示异常亮红灯时，请进入「设置 → 数据」，选择「重置设备身份」或「轮换设备身份」。

# 红果TV 更新说明

本次更新重点改善手机端找剧与播放体验、弱网连续播放，以及手机和电视之间的互联操作；同时加入无需登录的本机预约与上线提醒，并修复部分详情加载和播放进度问题。

## 手机端

### 找剧与内容推荐
- 「猜你喜欢」和剧场推荐会参考近期观看时长、完播情况、收藏内容及搜索记录调整推荐顺序，让推荐内容更贴近平时的观看兴趣。
- 优化沉浸式首页的视频预览与切入播放体验，提前准备相邻内容；进入播放页时尽量沿用已经准备好的画面，减少重复加载和等待黑屏。

### 播放与弱网体验
- 自动高清优先模式会结合实际网络速度和缓冲情况调整清晰度：网络持续不佳时适当降低画质，网络稳定后再逐步恢复，减少卡顿和画质频繁跳动。
- 手动固定清晰度时仍以用户选择为准，不会擅自切换。
- 修复弹幕分批加载时，迟到的弹幕直接出现在画面中间的问题；补齐白色等弹幕颜色的显示。
- 长按画面可临时加速，松开立即恢复原速度；取消长按后下滑锁定倍速的操作，避免临时加速被意外保留。

### 本机预约与上线提醒
- 待上线剧集支持直接记在本机，未登录也能预约；关闭云同步时，预约和取消只影响本机，不会修改账号云端数据。
- 已知上线时间的预约剧集到点后，会在应用内弹出提醒，可直接打开详情，也可以确认后稍后再看。
- 「我的预约」会区分本机预约与账号预约，方便查看和管理。

## 电视端

### 播放与进度
- 优化连续播放和相邻集预热衔接，切换剧集时更好地复用已准备的播放内容，减少重复加载与画面空窗。
- 进度条显示更加平滑；暂停或缓冲时跟随真实播放位置停住，不再出现进度继续前跑、随后又回退的情况。
- 拖动进度、切换剧集或接收手机流转进度后，进度显示会及时对齐新的播放位置。

### 详情与预约
- 详情加载失败后点击「重新加载」，会留在当前详情页重新获取内容，不再错误退回排行榜等上一页。
- 兼容没有可播放分集的作品详情，避免空分集数据导致详情页一直显示加载失败；符合预约条件的作品仍可直接预约。
- 电视端同样支持本机预约和「预约已上线」弹窗提醒，不需要先登录账号。

## 手机与电视互联

- 手机连接电视后，互联页面新增应用遥控操作，可通过方向控制盘操作电视端应用，并调节电视实际音量。
- 优化视频流转时的播放进度衔接，优先采用较新的观看位置，减少切换后进度倒退；手机接管电视播放时会暂停电视端，避免两边同时出声。
- 局域网地址会随 Wi-Fi 或有线网络变化自动刷新，减少网络切换后设备地址未更新导致的连接问题。
- 改进电视 ADB 设备扫描与断线恢复；推送安装后可尝试直接打开电视安装界面，减少手动寻找安装包的步骤。

## 其他调整

- 本机预约支持手机与电视之间同步合并；取消后的记录会保留必要的同步状态，避免旧数据把已取消的预约重新带回来。
- 预约提交会核对云端实际记录，未得到确认时不会误报为账号预约成功；预约与取消失败时保留本机记录，避免数据丢失。
- 优化搜索词处理及推荐内容为空时的恢复体验。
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

**累计下载：5,609 次** · **最新版本：红果TV正式版 2.3.3**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.3.3 | 188 |
| 红果TV正式版 2.3.2 | 217 |
| 红果TV正式版 2.3.1 | 346 |
| 红果TV正式版 2.3.0 | 70 |
| 红果TV正式版 2.2.6 | 274 |
| 红果TV正式版 2.2.5 | 63 |
| 红果TV正式版 2.2.4 | 42 |
| 红果TV正式版 2.2.3 | 15 |
| 红果TV正式版 2.2.2 | 95 |
| 红果TV正式版 2.2.1 | 60 |
| 红果TV正式版 2.2.0 | 165 |
| 红果TV正式版 2.1.3 | 400 |
| 红果TV正式版 2.1.2 | 285 |
| 红果TV正式版 2.1.1 | 149 |
| 红果TV正式版 2.1.0 | 337 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
