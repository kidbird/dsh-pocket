# 06 · 风险、决策记录与待验证项

> 最后更新：2026-12-26。基线上游 `b383710` / dsh-pocket `v2.13.4` / DSH `0.3.0-rc.5`。
> 本文记录「为什么这么定」「什么可能会坏」「下一步验证什么」，实现过程中有变化要回来改这里。

## 1. 决策记录（已定的，附理由）

| 编号 | 决策 | 理由 / 代价 |
| --- | --- | --- |
| ADR-01 | App 是**原生壳 + Web 容器**（SwiftUI+WKWebView / ArkTS+ArkWeb），不重写 DSH 聊天 UI | DSH 的 Agent/终端/文件/审批全在 Web；重写等于追一个移动版 DSH。代价：网页在手机上的体验受 DSH 移动适配质量限制 |
| ADR-02 | **设备簿只存在 App 本地**（不引入云同步/登录） | 现有 dsh-pocket 没有多主机注册接口；本地数据零服务端改动。代价：换手机要重新添加设备 |
| ADR-03 | **每个端点绑定自己的 PIN**，PIN 只存系统安全存储（Keychain / Asset） | 同一主机的局域网 PIN 和公网 PIN 不同；Quick 还会轮换。模型里只能出现 `credentialRef`，不能出现明文 |
| ADR-04 | 首版**不做 mDNS/网段自动发现**，只扫码或粘贴链接 | dsh-pocket 没有广播服务；扫未知 IP 有隐私与安全问题。后续可加「同一 Wi-Fi 设备发现」作为增强 |
| ADR-05 | 端点失败时 failover；**认证失败不自动换端点** | 避免拿着错误 PIN 撞 5 次/60 秒限速；错误 PIN 是用户可解的。自动换端点也会误把别的 PIN 试到别的服务上 |
| ADR-06 | 「发任务」**P0 = 直接使用 DSH 自带输入框**；P1 的「设备列表直接发」需要插件加小扩展（draft handoff） | 不需要改插件、现在就能用；P1 不破坏兼容（必须有降级） |
| ADR-07 | App 源码放同一个 fork 的 `apps/ios`、`apps/harmony`；**不修改** 上游插件文件；`main` 用 merge 跟随上游 | 上游同步成本最低；见 [05](05-upstream-sync.md)。README 只有在开头加了一行入口链接，是唯一的例外 |
| ADR-08 | 分发：iOS 先 TestFlight（内部）→ App Store；鸿蒙先内部测试 → AppGallery | 真机调试与审核规则见 [03 §1](03-platform-prerequisites.md)。不走「iOS 企业证书/侧载」作为正式路线 |
| ADR-09 | App 侧不做自己的账号系统；**保留** dsh-pocket 的 PIN + Cookie 认证 | 没有中间账号等于没有云端纵深；也符合 4.2.7 关于「账号由主机管理」的方向 |
| ADR-10 | 不引入分析/统计/广告 SDK；日志脱敏 | 这是本地开发者工具，隐私风险低；上架隐私标签更简单 |
| ADR-11 | App 的最小支持基线：dsh-pocket **2.13.4**、DSH 0.3.x、iOS 17+（待定）、HarmonyOS 6.0/API 21（待定） | 2.13.4 含 cookie/https/login 等近期修复；更老版本的登录页/响应拦截行为不一样，不承诺 |
| ADR-12 | 先把文档和方案提交，**不**现在就写 App 代码 | 真机 M1 验证前投入完整工程风险大；见 §4 S-01 起 |

## 2. 风险登记表

| ID | 风险 | 可能性 × 影响 | 依据 / 说明 | 缓解 / 触发后动作 |
| --- | --- | --- | --- | --- |
| R-01 | **App Store 4.2 Minimum Functionality 被拒** | 中 × 高 | 指南原文：「If your app is a wrapper … without adding unique, high-quality experience … you should consider developing a native app…」App 是自托管 DSH 的 Web 容器，容易被看作 wrapper | 在审核备注说明这是「用户自己电脑上的 DSH 的配套连接器」，强调原生增量（多主机簿、扫码、多路径、安全存储、App 锁）；给审核员可用的 **Demo 主机**；准备 LAN 使用视频；被拒则用 4.2.3 的「配套 App」申诉思路，或先走 TestFlight/Unlisted App、再做原生增强。**这是本项目最大的非技术风险** |
| R-02 | **4.2.7 Remote Desktop 适用性** | 中 × 高 | 条款 (a) 写 host 与 client 都须在 local and LAN-based network；你还要公网（Cloudflare）与专网（EasyTier）。无法保证 Apple 不把该条用来审阅 | 不隐藏公网能力：审核备注写明 Cloudflare Tunnel 用途；强调主机是用户自有、所有软件在 host 执行、app 只是显示它；账号不在 app；非云 thin client。若被卡：沟通/申诉；或提供「仅本地网络」的编译/白名单开关（**尚未实现，是否要做待定**）。这也可能成为「必须先做 LAN-only 版本」的触发条件 |
| R-03 | 审核员 Demo 主机被滥用 / 泄露你的主机 | 中 × 高 | 需要公网 Demo 主机 + 临时 PIN；审计和限额不可少 | 用**专用隔离主机或独立 DSH profile**，不放用户真实资料；发临时 PIN，审核完立即换 PIN/关隧道；开启 Cloudflare 访问日志，任务可重置；不要把生产主机的 PIN 写进公开文档/仓库 |
| R-04 | **手机端加入 EasyTier 专网没有现成官方路径** | 高 × 中 | EasyTier README 列的平台是 Win/macOS/Linux/FreeBSD/Android（不含 iOS、HarmonyOS；以抓取时为准）。手机不装组网客户端就进不了 10.x 专网 | iOS：主机上开 **EasyTier 的 WireGuard Portal**，iPhone 用 WireGuard 官方 app 加入（已给出参考命令，见 03 §3.2）；或直接用 Cloudflare Named。HarmonyOS：第三方 EasyTier-ArkTS 项目（非官方、需自测），或同样走 WireGuard 客户端（需确认 AppGallery 可用），否则 Cloudflare。**这是「专网即可」需求能否成立的关键，先验证** |
| R-05 | Quick Tunnel URL 每次变化 / 限流 | 中 × 中 | dsh-pocket 文档明示应为临时；quick URL 随 `cloudflared` 重启而变 | 长期用 **Named Tunnel**；App 的「Quick URL 失效」有专门错误页引导重新扫码；提醒用户不要把它当稳定入口 |
| R-06 | DSH Web 的 DOM/接口变化 | 中 × 中 | 登录页检测、P1 draft 注入依赖 DOM；移动适配本身就是上游用 `data-*` 属性做的 | P0 尽量只依赖「用户看得到就能点」；DOM 检测失败时降级：显示普通登录页让用户手动输 PIN；跑 E2E 冒烟（登录页结构是否仍含 `form[action="/pocket-login"]`）。升级后先验回归 |
| R-07 | 主机重启 / dsh-pocket 重载后所有 Cookie 失效 | 高 × 低 | `sessionKey` 每进程随机；文档明确所有设备要重新 PIN | 错误页明确提示「需要重新验证」；允许再次用保存的 PIN（一次）；不要把这个当网络故障反复 failover |
| R-08 | App 自动重试 PIN 触发限速锁定 | 中 × 中 | 每 IP 60 秒 5 次失败 → 锁 60 秒 | PIN 失败只自动重试一次；之后必须用户操作；展示 429/锁定说明；本地也做冷却计数 |
| R-09 | WebView 内存大 / WebContent 进程被系统杀 | 中 × 中 | 多 WebView、多个终端页 | 最多保留 2–3 个热 WebView；`takeSnapshot` 后销毁；处理 `webViewWebContentProcessDidTerminate` → reload `lastURL`；内存告警优先回收非当前页 |
| R-10 | iOS 本地网络权限 / ATS 明文 HTTP 被拦 | 中 × 中 | iOS 14+ 访问本地网络会弹权限；ATS 默认禁 http；需 Info.plist 声明 | Info.plist 声明 `NSLocalNetworkUsageDescription`、`NSAllowsLocalNetworking`；不要放开任意 ATS，只针对本地网络；首次进页面给说明。失败时错误分类要能区分权限拒绝并引导设置 |
| R-11 | 鸿蒙侧 API/机型差异 | 中 × 中 | Asset Store、Scan Kit、ArkWeb 的 API 版本不同；第三方 EasyTier 非官方 | 选 API 21 / HarmonyOS 6.0 基线（按 03）；真机+模拟器各测；权限在运行时申请；保留「粘贴链接代替扫码」降级 |
| R-12 | 自动同步冲突或改坏上游文件 | 中 × 中 | 如改 README 时上游也改同一段；上游改 workflow 文件导致 token 权限 | 遵守 [05 §2](05-upstream-sync.md) 的归属规则；只保留 README 一行；冲突时取上游再重加链接；冲突时 workflow 不推送；本地测试后再推 |
| R-13 | 定时 workflow 被 GitHub 停用（60 天无活动） / fork 默认关闭 Actions | 中 × 低 | GitHub 文档 | 首次启用 Actions + 手动 dispatch；文档写清；如果忘了同步，本地手动 merge；检查 `git rev-list --left-right --count` |
| R-14 | `GITHUB_TOKEN` 权限不足导致 push 失败（含 workflow 文件） | 中 × 中 | 组织策略可能把 Workflow permissions 设为只读 | 打开 Actions 读写权限；不行就 fine-grained PAT（只给该 fork）；上游若改 workflow 文件也可能需要 Workflows 权限 |
| R-15 | 许可证 / 品牌 / 重新打包争议 | 低 × 中 | 根 LICENSE 是 GPL-2.0（README badge 处写 GPL-2.0）；「DSH Pocket」是上游品牌 | 再确认 LICENSE 文本；文档和 App 中注明来源；不要用上游 logo 做下自家图标（除非获许可）；App 名建议先以「dsh-pocket app」等非混淆性名称，商标问题必要时咨询。不是法律意见 |
| R-16 | 范围膨胀（原生聊天、推送、后台下载、完整 VPN 内嵌） | 高 × 中 | 每一项都要几周甚至要服务器 | 本文与 02 的非目标已划清：P0 不做推送、不做原生聊天；专业 VPN 走系统组件；所有新需求按 FR 优先级 |
| R-17 | Apple / 华为开发者账号流程拖时间 | 中 × 中 | Apple 组织账号 D-U-N-S；华为实名/备案/软著 | 马上开始申请，别等代码写完；个人账户先上 TestFlight/内部测试也可。中国 App 备案/软著要提前了解（03 §1、§2） |
| R-18 | 双平台同时做完的工期风险 | 中 × 中 | 一个人/小团队，Swift + ArkTS 双栈 | 先 iOS 壳 MVP（M2）再鸿蒙（M3）；文档先共用；不要两边同时铺开 |

## 3. 必须提前做的外部确认

1. **你有没有 Apple Developer Program 会员、华为开发者账号？** 个人还是组织？这决定上架路径、时间、费用（03 文档有流程）。
2. **目标机型与最低系统版本**：iPhone 型号 / iPad / 鸿蒙版本（是否 ≥ 6.0、API 21）；决定能不能用 Swift Observation / ArkWeb 新 API。
3. **EasyTier 手机上如何组网**：你打算 iOS 用 WireGuard Portal 吗？鸿蒙手机有第三方 EasyTier 客户端吗？如果手机既不能 WireGuard 也没有第三方客户端，那「EasyTier 专网」只能变成：拿着笔记本当网关，或只用 Cloudflare。
4. **收件范围**：只自己用，还是给团队/公开上架？前者可以 TestFlight/内部安装（仍然需要开发者账号）；后者要隐私政策、支持网址、审核 Demo、备案等。
5. **App 名与许可证**：是否沿用「DSH Pocket」名、仓库继续 GPL-2.0、App 是否与仓库同许可。
6. **P1 功能是否要第一版**：设备列表里直接发任务、通知，还是先把 WebView 壳做扎实。
7. **「认证部分需要保留」的边界**：我们理解 = 保留 dsh-pocket 的访问 PIN/局域网 PIN/Cookie/限速/设置页；不做 App 自建账号、不自设免登录。若你还有别的想法（比如指纹代替 PIN？）请澄清——目前设计是把 App 锁当可选项，不替代 PIN。

## 4. 待验证 Spikes（按顺序）

> 每个 spike 都要写「结论 / 日期 / 证据」回填本节；M1 先做 S-01 再写 UI。

| ID | 问题 | 方法 | 通过标准 |
| --- | --- | --- | --- |
| S-01 | iOS WKWebView 能否打开局域网 `http://<ip>:3081/?token=…` 并正常用 DSH | 最小 SwiftUI 工程 + WKWebView，iPhone 真机与 Mac 同 Wi-Fi | 能完成 PIN 登录、看到会话列表、打开会话、发一条消息并看到流式回复；无 ATS/本地网络报错 |
| S-02 | 鸿蒙 ArkWeb 同样能打开并登录 | DevEco 最小工程 + Web 组件；真机 | 同 S-01；明文网络配置正确；Cookie 在页面间保持 |
| S-03 | iPhone 通过 EasyTier WireGuard Portal 加入专网并访问 `10.126.x.x:3081` | 按 03 §3.2 在主机跑 `--vpn-portal`，iPhone WireGuard app 导入配置 | 能打开主机地址页面并登录；关掉手机 4G、只留 Wi-Fi + WireGuard 也能 |
| S-04 | 登录页 DOM 检测 | 读取 2.13.4 登录页 HTML：`form[action="/pocket-login"] input[name=token]` 是否存在；在 Safari/DevTools 验证 | 能可靠判断「需要 PIN」；不能则用「加载完成就提示输入 PIN」的保守方案（可接受） |
| S-05 | Cookie 持久性与失效后的表现 | 重启 App；再重启主机 dsh-pocket；各观察一次 | 重启 App 不用重登；主机重启后明确显示「需要 PIN」而不是无限重试 |
| S-06 | 4G/5G 下 Named vs Quick | 手机断 Wi-Fi，分别打开两类 URL | Named 可以；Quick 可用但记录 URL 变化；验证 10 分钟断网恢复 |
| S-07 | WebView 池化内存 | iPhone 旧机型开 4 个 DSH 会话（3 个 WKWebView） | 不触发崩溃；内存告警时能回收；回切 ≤ 2 秒可接受（记录实际值） |
| S-08 | P1 draft handoff | 在 2.13.4 上验证：页面 JS 调 `/dsh-pocket` RPC 是否带 DSH 认证；可否从 URL 参数/存储传 draft；composer 的 DOM | 证明可行或明确否定；不可行就继续 P0 并在 04 §9 记录 |
| S-09 | WebView 的 JS 弹窗 / 文件上传 / 下载 / 审批交互 | 在真机 DSH 页面点审批、`<input type=file>`、下载文件 | 原生 delegate 都实现；不出现点了没反应 |
| S-10 | GitHub Actions 权限与首次手动 dispatch | 提交 workflow 后在 fork Actions 里 Run workflow | 日志显示成功；修改 workflow 权限问题有结论（用 GITHUB_TOKEN 还是 PAT） |
| S-11 | Apple 对这类 App 的审核信号 | 先做 TestFlight 外部测试（需 Beta App Review）或直接预约审核；读 reviewer 反馈 | 得到 4.2 / 4.2.7 的真实结论；据此调整或申诉 |
| S-12 | iPad 分屏 + 软键盘 + 安全区 | iPad 模拟器/真机，Stage Manager | WKWebView 输入框不被键盘挡、旋转正常；Web 的 viewport-fit=cover 不顶到 Home indicator |
| S-13 | iOS 本地网络权限弹窗文案 / 触发动机 | 首次访问局域网 IP，看系统弹窗；测试用户拒绝后的引导 | 文案提前写进 Info.plist；被拒后能提示去设置开 |
| S-14 | WebView 重建后 DSH 页面恢复 | 销毁-重建 WebView → 载 lastURL | 会话仍在（主机端数据）；可接受地恢复；不丢已发送内容（未发送草稿不强求） |
| S-15 | 本地测试环境漂移 | 复跑 `PATH` 排除 Homebrew 的 `npm test` | 301 pass；若上游改测试需重记基线 |

## 5. 尚未决定的问题（有答案后回填）

- 首发平台顺序？我们建议 iOS 先验证（工具链与审核更明确），HarmonyOS 并行只做 M1 spike；待你确认。
- 最低支持：iOS 17 or 18？HarmonyOS 6.0 / API 21？(03 给了建议，未定)
- App 名称、Bundle ID / Harmony bundle name、图标、品牌。
- App 代码许可证；是否公开仓库（当前是 public fork）。
- 是否需要「仅局域网模式」构建作为审核备选（响应 R-02）。
- 是否要 iCloud Keychain 同步 PIN / 是否允许备份 PIN。
- 是否开启 App 锁（Face ID / 指纹）默认（建议默认开启；用户可关）。
- 是否要做 App 的 URL scheme 深链（`dshpocket://…`）以支持自动化；首版不需要。
- 是否接入 router 或只有直连；是否要在 App 里管理 Cloudflare 账户（**不做**，只填 URL/paste）。
- 是否需要桌面端（macOS / Windows）配套——暂不在范围。

## 6. 证据与参考

官方（2026-12-26 抓取）：

- Apple App Review Guidelines：<https://developer.apple.com/app-store/review/guidelines/>（4.2 最低功能、4.2.7 Remote Desktop Clients）
- Apple Upcoming Requirements：<https://developer.apple.com/news/upcoming-requirements/>（2026-04-28 起 SDK 26；2026-09-09 起 iOS 13+）
- Apple Developer Program（99 USD/年）：<https://developer.apple.com/programs/whats-included/>、<https://developer.apple.com/programs/enroll/>
- Apple Xcode Releases：<https://developer.apple.com/news/releases/>（Xcode 27.3，2026-12-14）
- TestFlight：<https://developer.apple.com/testflight/>；Unlisted App Distribution：<https://developer.apple.com/support/unlisted-app-distribution/>
- 华为 DevEco Studio：<https://developer.huawei.com/consumer/cn/deveco-studio/>；HarmonyOS：<https://developer.huawei.com/consumer/cn/harmonyos/>；AppGallery Connect：<https://developer.huawei.com/consumer/cn/appgallery/>
- EasyTier：<https://github.com/EasyTier/EasyTier>（README、WireGuard Portal 章节；HarmonyOS 第三方 EasyTier-ArkTS：<https://github.com/FrankHan052176/EasyTier-ArkTS>，ZeroTier-HarmonyOS：<https://github.com/HarmonyRun/ZeroTier-HarmonyOS>，均非官方、未验证）

本仓库：

- `docs/app/01`〜`05`、[README](README.md)
- 基线核对：`git rev-parse HEAD` = `b383710…`；`gh repo view kidbird/dsh-pocket --json parent` → `shaobeichen/dsh-pocket`
- 测试：`npm test` 301 pass（去掉 PATH 中 Homebrew 的 cloudflared 后）；默认 PATH 下 1 fail（环境问题）
- 已推送 fork：`f6ea143`（docs + workflow）；push 后 `Test` workflow 成功；手动 dispatch `Sync upstream` 成功（2026-12-26，当时无上游变更）
- 上游相关讨论：issues/PR #227（iOS 登录 connector 404 兜底）等已写入 01。
