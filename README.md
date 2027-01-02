# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.3.8**

- [下载最新版 HongguoTV-2.3.8.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.3.8/HongguoTV-2.3.8.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

> **设备身份提示：** 当首页信标显示异常亮红灯时，请进入「设置 → 数据」，选择「重置设备身份」或「轮换设备身份」。

# 红果TV 更新说明

## 电视端

### 新增观看统计
- 在「追剧」页面新增「观看统计」入口，紧跟「我的预约」，可通过遥控器快速进入。
- 新增独立的全屏统计页面，展示今日观看时长、本周观看时长、近90天观看剧数及常看类型。
- 支持每天、每周、每月三种统计维度；每日可查看近7天的24小时分布，每周查看周一至周日，每月查看近90天覆盖的自然月。
- 支持真人剧、漫剧、AI剧分类筛选及剧集观看时长排行。
- 从排行进入剧集详情后，返回可保留原统计页面及筛选状态。
- 优化统计数据为空、读取失败等状态的展示。

### 优化遥控器与焦点体验
- 多季剧集季签改为横向滚动，支持遥控器左右切换。
- 修复选集面板中季签与集数格子的部分焦点跳转问题。
- 调整大型海报、演员卡片及榜单卡片的焦点反馈，减少聚焦缩放引起的列表抖动。
- 优化禁用按钮的焦点保持及详情返回后的焦点恢复。
- 搜索页面进入时默认聚焦屏幕键盘开关，方便遥控器操作。

## 手机端

### 优化观看统计图表
- 调整每日统计图横轴，使用0时、6时、12时、18时和24时整点刻度。
- 修正时间刻度与柱体位置关系，优化首尾刻度对齐。
- 将底部短刻度线调整至柱体下方，避免与柱体重叠。
- 优化每周、每月图表的标签对齐。

### 设置调整
- 设置页面增加「清空观看统计」操作，可清除本机观看时长、时段分布及播放流水统计。
- 清空观看统计不影响观看历史、收藏与播放进度。
- 搜索历史仍可在搜索页面清空。

## 手机与电视

### 完善观看统计与局域网同步
- 为观看时长账本补充剧集题材记录，完善常看类型统计。
- 题材信息随观看统计进行局域网同步，并兼容没有题材记录的旧数据。
- 优化统计数据分包与合并处理。

### 评论与弹幕显示优化
- 统一处理评论、剧评、热评及互动弹幕中的平台表情码，改善表情显示。
- 优化手机发送至电视的互动弹幕表情显示。

## 播放体验与清晰度优化
- 修复下一集预载清晰度可能受瞬时网络状态影响而提前降低的问题，预载档位遵循用户清晰度设置及当前已生效的弱网限制。
- 优化预载流档位校验，避免清晰度或弱网档位变化后，使用不匹配的旧档位缓存接管播放。
- 修复上一集的临时解码降档、错误重试及恢复计时状态影响下一集的问题。
- 优化切集时的弱网状态复位：清理上一集的临时检测证据和恢复计时，同时保留当前有效的弱网画质限制；网络仍弱时不会强行恢复高清。
- 优化慢首块证据归属，按当前剧集及主播放请求校验，避免旧集迟到任务或后台预载任务干扰当前播放的弱网判断。
- 保留真实重缓冲确认、带宽验证及稳定播放恢复机制，避免因单次网络波动误触发降档。

## 其他优化
- 补充观看统计、题材同步、图表布局及遥控器焦点相关回归测试。
- 优化多处页面交互细节。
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

**累计下载：6,224 次** · **最新版本：红果TV正式版 2.3.7**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.3.7 | 206 |
| 红果TV正式版 2.3.6 | 102 |
| 红果TV正式版 2.3.5 | 181 |
| 红果TV正式版 2.3.4 | 73 |
| 红果TV正式版 2.3.3 | 228 |
| 红果TV正式版 2.3.2 | 225 |
| 红果TV正式版 2.3.1 | 346 |
| 红果TV正式版 2.3.0 | 70 |
| 红果TV正式版 2.2.6 | 275 |
| 红果TV正式版 2.2.5 | 63 |
| 红果TV正式版 2.2.4 | 42 |
| 红果TV正式版 2.2.3 | 15 |
| 红果TV正式版 2.2.2 | 95 |
| 红果TV正式版 2.2.1 | 60 |
| 红果TV正式版 2.2.0 | 169 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
