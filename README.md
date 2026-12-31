# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.3.6**

- [下载最新版 HongguoTV-2.3.6.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.3.6/HongguoTV-2.3.6.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

> **设备身份提示：** 当首页信标显示异常亮红灯时，请进入「设置 → 数据」，选择「重置设备身份」或「轮换设备身份」。

# 红果TV 更新说明

## 手机端

- **预约上线提醒更直观：** 多部预约剧集同时上线时集中展示，不再逐部弹窗。可点击海报或「去看看」进入详情，也可以单独标记已读，或一次性全部已读。
- **修复已上线预约的详情入口：** 从预约列表或上线提醒进入剧集时，会按官方预约编号查找对应正片，不再仅凭剧名猜测。匹配成功后直接打开正确剧集，减少进入旧预约页、空集详情的情况。
- **修复上线后仍显示预约操作：** 已确认上线的剧集不再显示「立即预约／取消预约」入口，避免把已上线正片误当成待上线剧集。
- **空详情可重新获取：** 待上线期间取得的空分集详情不再长期复用；剧集上线后再次进入，会重新请求详情，避免一直停留在旧的空集页面。

## 电视端

- **预约上线提醒改为海报列表：** 多部剧同时上线时集中展示，可横向浏览海报，逐部标记已读或全部已读；点击海报进入对应详情。标记已读不会删除预约记录。
- **优化绿屏保护默认设置：** 电视端新安装默认开启非对齐分辨率自动降档，降低部分设备播放特定 1080P 画面出现绿屏或卡死的概率。此前手动关闭过的用户继续保持关闭，不会被升级强制改回。
- **修复已上线预约详情：** 从预约入口进入时优先定位到官方对应的在播正片；已上线剧集不再出现不合适的预约按钮，空分集详情重新进入时也会刷新。

## 手机与电视互联

- **连接后自动同步资料：** 手机与电视建立连接后自动发起一轮资料同步，减少每次连接后手动点击同步的操作。
- **避免重复同步：** 按连接会话识别同步时机，同一会话内的重复连接状态回调不会反复触发全量同步；断开后重新连接仍会重新同步。
- **同步失败自动补试：** 首次发送遇到连接握手时序问题时会进行有限重试，减少刚连上就显示同步失败的情况。

## 其他优化

- 预约入口与正片 ID 对应关系会保存在本机，后续再次打开可直接使用已确认的映射，减少重复查询。
- 预约编号无法唯一匹配或官方接口暂不可用时，不会按剧名强行匹配，仍保留原入口，避免误打开其他剧集。
- 手机端绿屏自动降档默认行为保持不变。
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

**累计下载：5,765 次** · **最新版本：红果TV正式版 2.3.5**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.3.5 | 57 |
| 红果TV正式版 2.3.4 | 66 |
| 红果TV正式版 2.3.3 | 219 |
| 红果TV正式版 2.3.2 | 217 |
| 红果TV正式版 2.3.1 | 346 |
| 红果TV正式版 2.3.0 | 70 |
| 红果TV正式版 2.2.6 | 275 |
| 红果TV正式版 2.2.5 | 63 |
| 红果TV正式版 2.2.4 | 42 |
| 红果TV正式版 2.2.3 | 15 |
| 红果TV正式版 2.2.2 | 95 |
| 红果TV正式版 2.2.1 | 60 |
| 红果TV正式版 2.2.0 | 166 |
| 红果TV正式版 2.1.3 | 400 |
| 红果TV正式版 2.1.2 | 285 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
