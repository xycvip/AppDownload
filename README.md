# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.2.1**

- [下载最新版 HongguoTV-2.2.1.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.2.1/HongguoTV-2.2.1.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

# 红果TV 更新说明

## 兼容性与启动

- 最低系统版本下调至 Android 6.0（API 23），适配更多老款电视和机顶盒。
- 启动页面统一为可配置目标，可选择首页标签、推荐放映、搜索、投播或外部应用；相关入口集中到布局设置中。
- 播放器改为按播放会话管理音频焦点，改善连续播放多集后声音丢失的问题。

## 推荐放映

- 冷启动默认进入推荐放映，优先展示可播放内容；首页数据延后加载，减少启动时等待。
- 推荐流增加跨启动游标记录和下一屏预取。退出应用再进入时，从上次消费位置继续向后获取，减少重复刷到已看内容的情况。
- 已看过的剧保留在队列尾部，不再简单删除；从信标入口恢复时，优先从第一部未看剧继续。
- 推荐流分页增加顺序合并、游标单向推进和空页停止策略，降低分页错乱、重复请求及启动补页造成的重复内容。
- 推荐放映期间优化交互与后台任务的并发调度，播放取流优先响应；预取、翻页和补齐分集仍在后台执行，避免后台任务挤占交互资源。
- 邻剧预热调整为优先准备下一部，再按顺序补充其他候选；切换剧集时取消过期预热任务，减少无效请求。
- 播放列表到达边界时不再循环跳回；接近列表尾部时提前加载下一页，并支持触屏滑动切换剧集。

## 播放与弹幕

- 优化弹幕文字缓存、宽度缓存及预热机制，改善弹幕密集或持续加载时的渲染稳定性，降低缓存达到上限后弹幕停止更新的情况。
- 播放会话与弹幕加载增加任务代次控制，避免旧加载任务覆盖新状态。
- 播放页信息与控制交互调整：补充剧集评分、热度等已有数据展示，优化选集抽屉中的观看进度显示。
- 修正播放页剧名与播放状态光柱的底部对齐。
- 单选弹窗打开后自动将焦点定位到当前选中项，遥控器操作不再需要先移动方向键才能看到焦点。

## 页面与信息展示

- 追剧页副标题顺序调整为“看过 · 收藏 · 预约”。
- 详情页“展开全部”改为内联交互，并优化遥控器焦点移动顺序。
- 首页大海报支持展示“接着看”来源；选择接着看时只展示实际观看记录，不再用推荐货架补足数量，避免混入无关内容。
- 启动选剧层补充官方角标、榜次和热度信息。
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

**累计下载：4,205 次** · **最新版本：红果TV正式版 2.2.1**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.2.1 | 18 |
| 红果TV正式版 2.2.0 | 140 |
| 红果TV正式版 2.1.3 | 398 |
| 红果TV正式版 2.1.2 | 281 |
| 红果TV正式版 2.1.1 | 148 |
| 红果TV正式版 2.1.0 | 327 |
| 红果TV正式版 2.0.3 | 99 |
| 红果TV正式版 2.0.2 | 90 |
| 红果TV正式版 2.0.1 | 61 |
| 红果TV正式版 2.0.0 | 121 |
| 红果TV正式版 1.1.50 | 290 |
| 红果TV正式版 1.1.49 | 809 |
| 红果TV正式版 1.1.48 | 46 |
| 红果TV正式版 1.1.47 | 350 |
| 红果TV正式版 1.1.46 | 234 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
