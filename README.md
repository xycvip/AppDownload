# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.2.3**

- [下载最新版 HongguoTV-2.2.3.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.2.3/HongguoTV-2.2.3.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

# 红果TV 新版本更新说明

## 播放与画面
- 新增画面旋转范围选择，支持横竖旋转和 360° 旋转。
- 新增播控跟随画面旋转，播放控制界面及弹幕可随画面同步转动。
- 优化旋转罗盘弹窗、角度选择及遥控器操作体验。
- 新增无人观看自动降屏，长时间无操作后自动降低亮度，随后释放应用常亮锁，由系统管理息屏。
- 优化暗屏唤醒逻辑，首次按键或触摸优先唤醒，减少误操作。
- 完善已看完状态识别，修复片尾退出或片源时长偏差导致的观看进度异常。

## 弹幕优化
- 优化重复弹幕合并机制，相同内容在一定时间窗口内合并显示。
- 新增重复数量动态递增效果，以 ×N 显示合并数量。
- 默认开启重复弹幕合并。
- 优化弹幕文字缓存与绘制，减少重复绘制开销。

## 云端同步
- 新增本地待上传队列，收藏、观看进度及删除历史先保存再上传。
- 优化弱网重试机制，减少应用退出或网络异常造成的同步记录丢失。
- 优化同步触发时机，按页面使用情况执行同步，减少无效后台请求。
- 优化账号切换、应用前后台切换后的同步处理。
- 账号页面增加待上传记录数量提示。
- 修复收藏状态及云端同步过程中的部分数据一致性问题。

## 内容与界面
- 修正真人剧、漫剧分类标识错误。
- 优化新剧推荐及上新日历的分类标签显示。
- 优化海报运营角标的文字对齐、热度信息缩放及剧名季号显示。
- 修复上新日历日期选中框显示问题。
- 优化新剧预约海报布局及遥控器交互体验。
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

**累计下载：4,321 次** · **最新版本：红果TV正式版 2.2.2**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.2.2 | 59 |
| 红果TV正式版 2.2.1 | 60 |
| 红果TV正式版 2.2.0 | 145 |
| 红果TV正式版 2.1.3 | 399 |
| 红果TV正式版 2.1.2 | 282 |
| 红果TV正式版 2.1.1 | 149 |
| 红果TV正式版 2.1.0 | 330 |
| 红果TV正式版 2.0.3 | 99 |
| 红果TV正式版 2.0.2 | 90 |
| 红果TV正式版 2.0.1 | 62 |
| 红果TV正式版 2.0.0 | 122 |
| 红果TV正式版 1.1.50 | 291 |
| 红果TV正式版 1.1.49 | 809 |
| 红果TV正式版 1.1.48 | 46 |
| 红果TV正式版 1.1.47 | 350 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
