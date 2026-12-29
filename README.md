# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.3.4**

- [下载最新版 HongguoTV-2.3.4.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.3.4/HongguoTV-2.3.4.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

> **设备身份提示：** 当首页信标显示异常亮红灯时，请进入「设置 → 数据」，选择「重置设备身份」或「轮换设备身份」。

# 红果TV 更新说明

本次更新重点扩展手机端电视设备管理能力，新增完整的 ADB 调试工具；同时优化手机与电视之间的数据同步、互动弹幕和局域网连接稳定性。

## 手机端

### ADB 调试台全面扩展

新增完整的电视设备管理工具，可通过 ADB 连接安卓电视或电视盒子。

- **设备健康监测：** 查看电视 CPU、运行内存、存储空间和 SoC 温度，并定时更新设备状态。
- **设备信息：** 查看电视系统与硬件信息，支持复制设备信息。
- **命令终端：** 提供常用命令预设、手动命令执行、历史记录、输出复制和全屏终端。
- **截屏与录屏：** 手机可远程获取电视原画截图，也可选择录制时长、分辨率和码率；完成后自动将文件传回手机。
- **应用管理：** 查看和搜索电视已安装应用，支持启动、停止、停用、启用和卸载。
- **文件管理：** 浏览电视存储目录，支持文件上传、下载、重命名和删除。
- **全局遥控：** 通过 ADB 发送电视按键，不局限于红果TV 应用内部。

支持手动输入电视 IP、局域网自动扫描，以及 Android 11 及以上系统的无线调试配对。

### 互动弹幕候选优化

- 手机连接电视后，可结合电视当前播放画面获取真实官方弹幕候选。
- 优先选择刚刚未能显示的弹幕，减少重复和无关候选。
- 优化候选时间筛选，避免未来才应该出现的弹幕提前发送。
- 焦点弹幕的原始热度可自动带入发送设置。
- 候选按来源分层，减少同一类型弹幕占满候选位置的情况。

### 互联页面整理

重新整理手机端互联页面的功能布局，将设备状态、电视播控、节奏控制、互动弹幕和更多服务分区展示，减少不同操作之间的跳转。

## 电视端

### 弹幕与手机互动协同

- 记录当前播放过程中未能显示的真实官方弹幕。
- 提供当前可见官方弹幕的只读快照，供手机端筛选互动候选。
- 不改变电视原有官方弹幕的排轨与正常显示流程。

### 局域网同步优化

- 大量收藏、历史和观看进度采用分片事务同步。
- 只有完整接收并合并成功后才更新资料，减少网络中断造成的不完整同步。
- 网络中断或同步失败时清理未完成事务，后续可以重新同步。
- 优化 Wi-Fi、有线网络和多网卡环境下的连接选择与切换。

### 安装与文件处理优化

- 优化安装包暂存、完整性校验和替换流程。
- 改善部分电视定制安装器对公共下载目录安装包的兼容性。
- 优化截屏、录屏文件接收与异常清理，减少电视端临时文件残留。

## 其他优化

- 优化 ADB 扫描并发策略，降低低性能设备上的瞬时资源占用。
- 增加扫描总超时和取消处理，离开扫描页面后及时释放网络资源。
- 优化局域网服务启动失败后的资源回收。
- 完善核心同步、弹幕候选及资源管理测试。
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
