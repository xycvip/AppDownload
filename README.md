# AppDownload

**红果TV Android APK 下载与版本更新仓库，提供最新版安装包、自动更新清单及历史版本信息。**

本仓库由第三方维护，集中提供红果 TV（HongguoTV）Android 应用安装包（APK）、版本信息、应用内更新清单和下载说明。用户可以在这里获取本仓库发布的最新版本，并通过固定的更新清单地址检查新版本。本仓库与红果 TV 官方运营主体无隶属或授权关系。

**项目关键词：** 红果TV、HongguoTV、Hongguo TV、Android、安卓应用、APK 下载、应用更新、版本发布、latest.json。

**English:** AppDownload is a community-maintained, third-party Android APK download and app update repository for HongguoTV. It provides APK releases, version metadata, and the app's update manifest. It is not affiliated with or endorsed by the official HongguoTV operator.

## 最新版本

<!-- BEGIN APP: hongguoTV -->
### 红果 TV

当前版本：**2.3.1**

- [下载最新版 HongguoTV-2.3.1.apk](https://github.com/xycvip/AppDownload/releases/download/hongguotv-v2.3.1/HongguoTV-2.3.1.apk)
- [应用内更新清单 latest.json](https://raw.githubusercontent.com/xycvip/AppDownload/main/hongguoTV/latest.json)
- [红果 TV 全部下载文件与说明](https://github.com/xycvip/AppDownload/tree/main/hongguoTV)

**本次更新说明**

> **设备身份提示：** 当首页信标显示异常亮红灯时，请进入「设置 → 数据」，选择「重置设备身份」或「轮换设备身份」。

# 红果TV 新版本更新说明

## 重点更新：全新手机端体验
- 本次更新重点新增并完善手机端界面，围绕手机竖屏使用场景重新组织首页、内容发现、详情、片单与底部导航，让手机端拥有独立、完整的浏览和操作体验，而不只是电视界面的缩小适配。
- 手机端 UI 的视觉风格与交互设计参考了开源项目 [OOIUa/hongguo-android](https://github.com/OOIUa/hongguo-android)。借鉴其优秀的 Android 原生界面设计思路与审美方向，并结合红果TV自身的功能结构和电视端体验进行实现与调整；此处说明的是 UI 设计参考，不代表直接复制对方代码。

## 手机端剧场与浏览体验
- 手机端剧场增加「综合」内容流入口，默认展示综合推荐；真人剧、漫剧和 AI 剧频道仍可分别浏览。
- 手机筛选页改为独立加载和分页，筛选条件、结果列表与剧场首页频道状态分开管理，从任意频道进入筛选页都不会覆盖原频道状态。
- 剧场增加主动刷新入口，刷新时清除相关页面缓存并重新请求当前频道内容，避免缓存期内重复看到旧列表。
- 手机海报角标和预约状态标识根据卡片实际宽度调整尺寸，在不同列数和屏幕宽度下保持协调。

## 评论互动
- 评论回复支持继续回复某条回复，正确保留被回复对象，形成多层楼中楼。
- 回复列表按回复关系分层展示，并限制缩进深度，避免层级过深挤压正文。
- 补充回复对象高亮、被回复者提示及本地即时显示，发布后再与服务端数据对齐。
- 评论和回复新增点赞、取消点赞操作，操作后即时更新显示；提交失败时会恢复原状态。
- 评论列表增加明确的手动刷新反馈，刷新成功后提示结果并回到列表顶部。
- 优化回复关系异常时的展示，并在云端暂未返回刚发布的回复时保留本次会话中的本地记录，减少回复短暂消失或层级丢失。

## 账号与云同步
- 修正账号写入时的剧集编号格式，收藏、观看进度和历史删除等操作会统一处理本地编号前缀，减少数据无法写入云端的问题。
- 云同步上行改为有限并发处理；手动同步遇到后台静默同步时会排队补执行，不再出现点击后没有反馈的情况。
- 取消收藏和删除观看记录增加快速同步通道，不必等待大量播放进度排队；删除标记会等云端确认记录确实消失后再清理，降低已删除内容重新出现的情况。
- 修正云端历史的已看完判定：结合当前集数与总集数识别整部剧是否看完，并保留原有播放进度判定方式。
- 修正同步数量统计，双方已有的相同记录不再重复计入下载数量；本机收藏和观看历史的保存上限提高至 5000 条。

## MP4 合并与播放
- 优化 MP4 合并时的音频时间轴处理，针对 AAC 编码延迟调整样本时间，并按每集音轨与画面轨道的时长差动态处理，减少连续合并后逐集累积的音画偏移。
- 修正 MP4 编辑列表中有符号时间值的解析，避免部分空编辑被误读为有效时间段。
- 优化 HEVC、AVC 编码参数归一化，忽略帧率、参数数组数量等不影响兼容性的逐集元数据差异，同时保留关键编码参数，减少同规格剧集被不必要地拆分。
- 当一部剧缓存内容因画质变化被分成超过 5 组时，跳过整剧合并并保留原分集，避免生成过多零散合并文件。
- 增加合并音轨时间戳连续性、编辑列表时间值和编码参数归一化相关回归测试。

## 首页推荐
- 优化手机端推荐首页的首屏加载；推荐内容首次返回空结果时会进行有限次数的自动重试，减少冷启动时偶发出现空页面的情况。
- 用户切换到其他频道后会停止为原频道继续重试，避免无效请求。

## 离线缓存与界面细节
- 缓存详情页增加返回缓存管理的快捷入口。
- 调整缓存列表底部留白，避免最后一项被手机端悬浮导航栏遮挡。

## 电视与手机操作细节
- 电视设备切换到手机界面时增加确认选项，可选择仅试用一次或长期使用；选择试用后，下次重新启动应用会自动恢复电视界面。手机和平板设备切换时不增加这一步确认。
- 手机播放页面保持屏幕常亮，退出播放页面后恢复系统原有息屏设置。
- 修复手机端切换剧集或频道后，新剧可能被旧的异步暂停状态再次暂停的问题。
- 调整电视端紧凑角标的行高与内边距，让小尺寸海报上的文字显示更贴合。
- 下载保存目录的界面名称统一显示为「Download/红果TV」；仅调整显示文案，不改变实际文件保存位置。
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

**累计下载：4,749 次** · **最新版本：红果TV正式版 2.2.6**

| 历史版本 | 下载量 |
| --- | ---: |
| 红果TV正式版 2.2.6 | 256 |
| 红果TV正式版 2.2.5 | 63 |
| 红果TV正式版 2.2.4 | 42 |
| 红果TV正式版 2.2.3 | 15 |
| 红果TV正式版 2.2.2 | 95 |
| 红果TV正式版 2.2.1 | 60 |
| 红果TV正式版 2.2.0 | 158 |
| 红果TV正式版 2.1.3 | 399 |
| 红果TV正式版 2.1.2 | 283 |
| 红果TV正式版 2.1.1 | 149 |
| 红果TV正式版 2.1.0 | 331 |
| 红果TV正式版 2.0.3 | 99 |
| 红果TV正式版 2.0.2 | 90 |
| 红果TV正式版 2.0.1 | 62 |
| 红果TV正式版 2.0.0 | 122 |

**每日下载趋势**

![红果TV每日下载趋势](stats/downloads.svg)

**仓库访问趋势**

![仓库访问趋势](stats/traffic.svg)

<sub>仅统计红果TV正式版 APK。访问数据需配置 TRAFFIC_TOKEN。</sub>
<!-- HONGGUOTV_STATS_END -->
