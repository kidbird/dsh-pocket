# DSH Pocket 移动端 App：现状分析与开发规划

> 快照日期：2026-12-26。分析对象：`kidbird/dsh-pocket` 的 `main`，基线 commit `b383710`（v2.13.4，与上游 `shaobeichen/dsh-pocket` 同步）。
> 目标读者：fork 维护者、App 开发、后续参与评审的协作者。
> 文档状态：**分析与方案已完成，App 尚未开始开发**。本文不把尚未实现的能力写成既成事实。

## 这个目录回答什么问题

用户想要的是：**一个原生手机 App，能看到多台运行 DSH（DeepSeek Harness）的设备、来回切换、在手机上给任意一台下发任务；认证不能丢；网络既可以是局域网 / EasyTier 专网，也可以是 Cloudflare 隧道 + 域名。**
同时要求：插件本身继续跟随上游；先把「两个平台 App 需要什么前提」「插件底层怎么工作」「当前全部功能」写清楚。

| 文档 | 内容 |
| --- | --- |
| [01 · 现状与底层实现原理](01-architecture-and-principles.md) | dsh-pocket 到底是什么、进程拓扑、鉴权、反向代理、WebSocket、隧道、自愈、客户端注入的完整拆解；以及它**不能**做什么 |
| [02 · 功能清单与 App 需求规格](02-feature-inventory-and-requirements.md) | 插件当前所有功能的清单；把这些能力翻译成 App 的功能/非功能需求、验收标准、以及「下发任务」的可行路径 |
| [03 · iOS / iPadOS / HarmonyOS 开发前提](03-platform-prerequisites.md) | 工具链、账号、真机、签名、SDK 版本、权限、上架成本与审核风险（含来源链接与日期） |
| [04 · App 架构设计草案](04-app-architecture-design.md) | 推荐技术路线（原生壳 + WKWebView / ArkWeb）、数据模型、多主机切换、认证保留、路由、代码落位与里程碑 |
| [05 · 上游同步方案](05-upstream-sync.md) | fork 如何持续跟随上游、`.github/workflows/sync-upstream.yml` 的设计与启用步骤 |
| [06 · 风险、决策记录与待验证项](06-risks-decisions-open-questions.md) | 关键决策与理由、平台风险、待做 spike 清单 |

## 一页结论

1. **dsh-pocket 现在不是一个「服务端 API」，而是一个「带认证和组网能力的反向代理 + 手机 Web UI 适配层」。** 它把 DSH 的 Web 页面原样转发给手机浏览器，并在 HTML 里注入少量 polyfill / transport shim；「App」最省力且最忠于上游的形态是 **原生壳 + WebView 打开同一套 DSH Web**，而不是重做聊天 UI。
2. **App 的核心增量不在聊天，而在「设备簿 + 多主机切换 + 凭据保管 + 路由」。** 主机侧插件目前只面对「一台主机」；多设备聚合应由 App 自己维护列表与活动设备，不需要改上游。
3. **认证必须保留 dsh-pocket 原有 PIN 模型。** 公网访问必须验证 PIN（quick tunnel 默认会轮换）；局域网默认也验证 PIN（可单独关闭）；manual LAN IP 走 LAN 凭据。App 不能绕过它，最好连登录页都复用现有的网页登录流。
4. **三平台原生实现：iOS/iPadOS 用 SwiftUI + WKWebView；HarmonyOS 用 ArkTS/ArkUI + ArkWeb。** 共享的只有协议、JSON Schema、测试夹具和设计规范；UI 不强行跨端。若想进一步省成本，可第二阶段评估 Kotlin Multiplatform 只共享非 UI 逻辑，但首版不建议。
5. **iOS 的硬前提是 Mac + Xcode + 99 美元/年的 Apple Developer Program**；**鸿蒙的硬前提是 DevEco Studio + 华为开发者账号 + 目标 HarmonyOS 版本**。没有这两个账号/工具链，就只能做原型，不能长期真机调试与分发。两者都建议 **iPhone + iPad 通用工程**、**一台 ArkTS 工程同时覆盖手机与平板**。
6. **上架审核的最大风险是 Apple 的 4.2（最小功能性）和 4.2.7（远程桌面类 App）。** 这不是普通浏览器套壳，但要在提审材料里讲清楚：连接的是用户自己的开发设备；主机在本地/局域网；任务执行和渲染都在主机；凭据由主机端授权。还要为审核准备一个可访问的 Demo 主机（命名隧道 + 临时 PIN），否则审核员连不上就会直接被拒。
7. **网络前提要单独确认：EasyTier 官方 README 目前只列 Windows/macOS/Linux/FreeBSD/Android，没有 iOS / HarmonyOS。** iPhone 可以用 EasyTier 的 WireGuard Portal + 官方 WireGuard 客户端接入；HarmonyOS 可能需要第三方客户端（如社区 EasyTier-ArkTS）或改用 Cloudflare 路径。因此 App 必须支持「同一个主机多条访问路径」并可手动切换。
8. **「下发任务」在 MVP 直接用 DSH Web 自带输入框即可**（这已经是「在手机上给设备发任务」）。若要做到「从设备簿选主机 → 直接填一句话发送」的快捷流程，需要一个经版本化的小插件 API；当前 DSH 0.3.0-rc.5 的会话创建接口属于内部实现，不能当成稳定契约——放到 P1 spike 里验证。
9. **插件继续跟随上游，App 代码不放在 `lib/`、`client/` 里。** 建议放在 `apps/ios`、`apps/harmony`（以及共享的 `protocol/`）；新增 `sync-upstream` 工作流自动合并上游 main（见 [05](05-upstream-sync.md)），发生冲突时由人工处理，绝不 force-push `main`。
10. **两个 App 第一阶段都先做「能用」：扫码/手动添加主机 → 设备列表 → 切换 → 原生安全存储 → 打开 DSH Web → 处理 PIN 登录与 Cookie → 断线重试。** 「快捷任务」「推送通知」「设备发现」属于第二阶段。

## 用户诉求 → 落点

| 用户的话 | 对应需求 | 谁来满足 |
| --- | --- | --- |
| 手机上能看到多台设备 | 设备簿、在线状态、元数据 | App（本地） |
| 可以来回切换 | 设备切换器 + 每设备独立 WebView 会话 | App |
| 能够在手机上下发任务 | DSH Web 的输入框（必须已有）；快捷发任务（P1） | 上游 DSH Web + App；快捷入口需小插件扩展 |
| 认证部分需要保留 | PIN 登录、30 天 Cookie、登出/更换 PIN | dsh-pocket（不变）；App 只保存与呈现 |
| 可以用局域网 | LAN URL（含手动指定 IP） | dsh-pocket 现有的 LAN 通道 |
| 用 EasyTier 自己组的专网 | 把 EasyTier 分配的 IP 当作 LAN 地址填进 App | 网络层 + App 的地址管理 |
| 通过 Cloudflare 服务器建隧道，域名访问 | Quick Tunnel / Named Tunnel | dsh-pocket 现有的公网通道 |
| 插件部分同步跟随上游 | 定期 merge upstream main；不污染插件文件 | fork 的 GitHub Actions + 人工解冲突 |

## 已核实 vs 建议（避免混淆）

- **已核实**（读源码 / 跑测试 / 读官方页面得到，标注了版本或日期）：dsh-pocket 的代理/鉴权/隧道实现、设置与 RPC 接口；本仓库 `npm test` 301/301 通过（用不包含 `/opt/homebrew/bin` 的 PATH 跑，见 [01 · 8 测试验证](01-architecture-and-principles.md#8-测试验证)）；Apple「Xcode 27 / iOS 27 SDK」时间表与 4.2/4.2.7 原文；Apple Developer Program 99 美元/年；DevEco Studio 6.0.1 / HarmonyOS 6.0.1 API 21（GitHub 旁证 + 华为官网下载页，页面可能随版本更新）；EasyTier README 的平台列表与 WireGuard Portal 用法。
- **建议 / 待验证**：SwiftUI 与 ArkTS 的具体架构、目录布局、`apps/ios` 与 `apps/harmony` 的命名、快捷任务插件 API、通知方案、EAS/Cloudflare 配置细节。这些在文档中分别标注为「建议」或进入 [06 的 spike 清单](06-risks-decisions-open-questions.md)。

## 建议的推进顺序

1. **先跑通最小闭环**：在 macOS/Xcode 建工程，WKWebView 打开一台通过 LAN 可达的主机（`http://<lan-ip>:3081/?token=<PIN>`），确认 PIN 登录页、Cookie、WebSocket 流式聊天、输入框、文件选择都正常。
2. **验证 Cloudflare 路径**：同一台主机的 named tunnel（固定域名）在 4G 网络下可用；`Origin`/`Host` 重写与 WS 在 App WebView 中没有额外差异。
3. **验证 EasyTier 路径**：在主机和手机加入同一专网后，用专网 IP 访问；如果没有 iPhone/HarmonyOS 的 EasyTier 客户端，记录替代方案（WireGuard Portal / 只用 Cloudflare）。
4. **再评估快捷发任务**：先从 DSH Web 内部找「选设备→自动进入可输入状态」的最轻方案；只有确实需要独立小页面时才加插件 RPC。
5. **上架前置**：准备隐私政策、App Store Connect / AGC 应用、审核用 Demo 主机与 PIN；阅读并准备 4.2 / 4.2.7 的说明材料。

## 相关链接

- 用户 fork：<https://github.com/kidbird/dsh-pocket>
- 上游：<https://github.com/shaobeichen/dsh-pocket>
- 当前基线源码：[lib/proxy.mjs](../../lib/proxy.mjs)、[lib/index.js](../../lib/index.js)、[lib/service.mjs](../../lib/service.mjs)、[lib/tunnel.mjs](../../lib/tunnel.mjs)
- 上游已有的「三通道独立管理」设计文档（v2.10.3 基线，未在 main 实现）：[docs/三通道独立管理改造方案.md](../三通道独立管理改造方案.md)
