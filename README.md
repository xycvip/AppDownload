# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.2.6**

- [下载最新版 HongguoTV-2.2.6.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.2.6/HongguoTV-2.2.6.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

> **设备身份提示：** 当首页信标显示异常亮红灯时，请进入「设置 → 数据」，选择「重置设备身份」或「轮换设备身份」。

# 红果TV 新版本更新说明

## 弹幕体验
- 弹幕合并规则进一步开放自定义：可分别控制滚动弹幕的「×N」显示和焦点弹幕开关，并调整统计时间窗、焦点触发条数及定格时长。
- 焦点弹幕新增「彩蛋」触发档，可将普通弹幕直接升格为焦点显示。
- 新增焦点弹幕外观设置：支持调整字号、同屏数量、位置样式、字体颜色、背景配色及透明度。
- 背景配色提供推荐、随机及多组渐变方案；相关设置保存在设备本地。
- 焦点弹幕的重复峰值统计改为使用可配置的滑动时间窗，合并与焦点判定共用同一统计窗口。
- 新增「剧集评论参与互动」开关：当当前集可用的焦点弹幕不足时，可从该集普通评论中选取高赞评论补充为焦点弹幕，并按评论点赞数参与热度展示。

## 选集与观看记录
- 播放页选集抽屉新增跨季浏览，可先预览其他季的剧集列表，不影响当前播放；选中具体剧集后再切换到对应季并播放。
- 选集抽屉展示同系列季签，支持对可预约的新季直接预约或取消预约。
- 优化选集抽屉的遥控器操作：增加剧集区间导航，打开面板后优先落在区间栏，方向键可在区间与剧集网格间操作，减少焦点跑到后台播放控件的问题。
- 修复详情页展开剧集列表时，展开状态下剧集内容可能无法显示的问题。

## 界面与操作
- 修复选项弹窗打开时初始焦点偶尔落空的问题，改为等待选项节点就绪后重试落焦。
- 选项较多时，弹窗列表限制最大高度并支持内部滚动，焦点选项可自动滚入可视区域。
- 优化播放页无人观看时的自动变暗效果，进一步降低画面亮度，同时保留少量画面轮廓，避免完全黑屏。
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

**累计下载：4,469 次** · **最新版本：红果TV正式版 2.2.5**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.2.5 | 51 |
| 红果TV正式版 2.2.4 | 41 |
| 红果TV正式版 2.2.3 | 15 |
| 红果TV正式版 2.2.2 | 95 |
| 红果TV正式版 2.2.1 | 60 |
| 红果TV正式版 2.2.0 | 149 |
| 红果TV正式版 2.1.3 | 399 |
| 红果TV正式版 2.1.2 | 283 |
| 红果TV正式版 2.1.1 | 149 |
| 红果TV正式版 2.1.0 | 330 |
| 红果TV正式版 2.0.3 | 99 |
| 红果TV正式版 2.0.2 | 90 |
| 红果TV正式版 2.0.1 | 62 |
| 红果TV正式版 2.0.0 | 122 |
| 红果TV正式版 1.1.50 | 291 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
