# 03 · iOS / iPadOS / HarmonyOS 开发前提

> 这部分回答「开发这两个平台的 App，需要什么前提准备条件」。所有外部事实都标了来源；**官网会更新，动手前请再点开确认**。检索快照：**2026-12-26**。
> 这里的「前置条件」只讨论**开发与分发**需要的账号/工具/知识；App 的具体功能要求在 [02](02-feature-inventory-and-requirements.md)，架构在 [04](04-app-architecture-design.md)。

## 0. 一张表看完

| 项目 | iOS / iPadOS | HarmonyOS（HarmonyOS NEXT / 6.x） |
| --- | --- | --- |
| 开发主机 | **必须 Mac**（Xcode 只能在 macOS 上运行） | macOS 或 Windows 64 位均可（官方 DevEco Studio） |
| 官方 IDE | Xcode（2026-12 最新 27.3，2026-12-14 发布） | DevEco Studio（官网当前 6.0.1 代；支持 HarmonyOS 6.0.1 / API 21） |
| 语言/UI | Swift、SwiftUI；WKWebView | ArkTS、ArkUI；ArkWeb `Web` 组件 |
| 账号 | Apple Account（开双重认证）→ 建议加入 Apple Developer Program（**99 USD / 会员年**） | 华为开发者账号（实名认证）+ AppGallery Connect |
| 签名/调试 | Xcode 自动签名；免费账号可试用（7 天过期），长期用付费开发者计划 | DevEco 自动签名；发布需 AGC 证书 / Profile |
| 真机 | iPhone / iPad（开发者模式 + 信任证书） | HarmonyOS NEXT 手机/平板（开发者模式 + USB 调试） |
| 测试分发 | 模拟器；TestFlight（内部 100 人、外部最多 10,000 人；外部需经过 Beta App Review） | 模拟器；DevEco 真机调试；AGC 邀请测试 |
| 上架 | App Store（也支持 Unlisted 不公开上架、Ad Hoc、TestFlight） | 华为应用市场（AppGallery）；需应用备案等 |
| 付费门槛 | **99 美元/年**（组织还需 D-U-N-S）；免费账号有 7 天签名等限制 | 开发者账号本身一般免费，但实名/企业资质、上架材料与备案需按规则办 |
| 当前这台 Mac | macOS 27.4 arm64；**未安装 Xcode**（`xcodebuild` 报只有 CommandLineTools） | **未安装 DevEco Studio** |
| 最低系统建议 | 部署目标建议 iOS 17+（首版）；同时支持 iPhone + iPad | 建议以 HarmonyOS 6.0 / API 21 为基线，兼容范围按真机测试确认 |

> 工具链版本是时效性信息：Apple 官方发布页显示 Xcode 27.3（27C47）为 **2026-12-14** 发布的最新正式版；DevEco Studio 6.0.1 / API 21 来自 2026-12 抓取的华为官网与 GitHub 旁证。请以开发当天的官网为准。

---

## 1. iOS / iPadOS

### 1.1 硬件与系统

- **一台 Mac**：Xcode 只能在 macOS 上跑；Windows 无法原生构建 iOS App（云 Mac / CI 可以，但本地仍需账号与签名资源）。
- macOS 版本要与 Xcode 版本匹配（用 App Store 或 Apple Developer 下载页推荐的系统；本机为 macOS 27.4 arm64，可直接安装 Xcode 27 系列）。
- 磁盘：Xcode + 模拟器通常要留出 ≥ 40–60 GB；另需一个 Apple ID。
- **真机**：至少一台 iPhone（最好还有 iPad）。**模拟器不能替代真机验证** Wi-Fi 局域网可达性、扫码、Cookie、WebView 与真实的蜂窝网络切换。
- 当前这台机器：macOS 27.4 arm64 ✅；**Xcode 未安装** ❌。先装 Xcode，再 `sudo xcodebuild -runFirstLaunch` 并同意许可。

### 1.2 账号与费用（都是硬前提）

1. **Apple Account**，并开启双重认证（2FA）。
2. **Apple Developer Program**：
   - 官方价格：**99 USD / 会员年**（本地币种可能不同）。[Membership Details](https://developer.apple.com/programs/whats-included/)。
   - 个人（individual）用个人 Apple Account 报名；组织（organization）需要**法人实体**和 **D-U-N-S Number**（苹果会核验），还要指定有法律授权的人。[Enroll](https://developer.apple.com/programs/enroll/)。
   - 会员包含 App Store 分发、TestFlight、App Store Connect 等工具。
3. **不加入付费计划的限制**：可以创建个人团队（Personal Team）跑真机调试，但签名有效期短（通常 7 天就要重签）、分发受限。**要长期使用 / TestFlight / 上架，请直接加入付费计划。**
4. **App Store Connect** 里建一个 App 记录：Bundle ID、名称、SKU、主语言、支持 URL、隐私政策 URL 等；每项审核与隐私问卷都要填。

### 1.3 工具链版本要求（关键时间点）

Apple 的 [Upcoming Requirements](https://developer.apple.com/news/upcoming-requirements/) 在 2026-12-26 显示：

| 生效日期 | 要求 |
| --- | --- |
| **2026-04-28 起** | 上传 App Store Connect 的 App 必须用 **Xcode 26 或更新**、基于 **iOS 26 SDK** 构建（同时列出 iPadOS/tvOS/visionOS/watchOS 26 对应 SDK） |
| **2026-09-09 起** | iOS / iPadOS App 的最低部署目标至少 **iOS 13** |
| 当前最新工具 | **Xcode 27.3（27C47）**，2026-12-14 发布（[Apple Releases](https://developer.apple.com/news/releases/)） |

- 新工程直接装最新 Xcode，使用 iOS 27 SDK 即可满足「Xcode 26+ / iOS 26 SDK+」要求；部署目标可以自己定（建议 iOS 17 起，既覆盖较多设备又减少旧 WebKit 适配问题）。
- 「最低部署目标」会逐年提高；提审前再看上述页面。
- 如果只想给**自己/朋友用**：TestFlight 或 Unlisted App Distribution（不公开出现于 App Store 搜索，但有链接的审核通过的人可装，需通过 App Review）可大幅降低曝光；但还是要付费开发者计划和审核。见 [Unlisted App Distribution](https://developer.apple.com/support/unlisted-app-distribution/)。

### 1.4 App 工程形态（建议）

- **SwiftUI** + 少量 UIKit（如需更细的 WKWebView 控制）。
- 一个 Xcode 工程，target 勾选 **iPhone + iPad**（TARGETED_DEVICE_FAMILY = 1,2），不要锁死竖屏。
- 最低部署版本：iOS 17（建议）；Swift 6 / Swift Concurrency。
- 第三方依赖越少越好：QR 扫码用 AVFoundation，密钥存 Keychain，二维码生成不需要（App 只扫不生成）。
- 工程生成方式可选：`.xcodeproj` 直接提交，或用 XcodeGen / Tuist 以 YAML 描述工程（**需要在团队内统一**；docs 暂按「一个普通 Xcode 工程」推荐，以降低门槛）。
- Bundle ID 示例：`com.kidbird.dshpocket`（需要唯一，在 Apple Developer / App Store Connect 注册；改名前考虑好）。

### 1.5 Info.plist / 权限 / 系统能力

> 下面是开发 iOS 壳时必须考虑的项目，**不是完整清单**；以 Xcode 当前 SDK 文档为准。

| 项目 | 用途/要求 |
| --- | --- |
| `NSLocalNetworkUsageDescription` | iOS 14+ 访问本地网络（192.168.x/10.x）会弹权限。文案必须明确："用于连接你在局域网中的 DSH 主机"。**缺失直接连不上/被系统拦截** |
| `NSCameraUsageDescription` | 扫描 dsh-pocket 的二维码需要相机权限 |
| `NSFaceIDUsageDescription` | 若做 App 锁（Face ID）需要；没有就删掉 |
| `NSAppTransportSecurity` → `NSAllowsLocalNetworking` | 允许加载局域网/本地网络的 HTTP 资源（LAN/EasyTier 是 `http://IP:3081`，不是 HTTPS）。不要图省事设 `NSAllowsArbitraryLoads=true` 全局放开 |
| `ITSAppUsesNonExemptEncryption` | 只用系统 HTTPS/TLS 时通常设为 `NO`（这是出口合规声明，**不是法律意见**）；有疑问按 Apple 的出口合规问答处理 |
| `UISupportedInterfaceOrientations` / `~ipad` | 手机与 iPad 的横竖屏配置；iPad 要支持多任务就别设 `UIRequiresFullScreen` |
| `UIApplicationSceneManifest` / 多窗口 | 若做 Stage Manager 多窗口需要（P2 可选） |
| Keychain Sharing | 仅当加 App Extension / 共享凭据时需要；不使用可不加 |
| `PrivacyInfo.xcprivacy` | 第三方 SDK 与 Apple 隐私清单要求；首版如无边 SDK 也要关注所需原因 API（如 UserDefaults 的 CA92.1） |
| 本地化 | 用 String Catalog（`.xcstrings`）或 `.strings`；至少 zh-Hans，预留英文 |
| `InfoPlist.strings` | 权限提示语的本地化（`NSLocalNetworkUsageDescription` 等） |

**网络注意点**

- **ATS**：JSON/HTTP 到 LAN 的明文要配置 `NSAllowsLocalNetworking`；Cloudflare 的 https 不受影响。不要为了调试就放开全局 HTTP。
- **WKWebView 的 Cookie**：默认的 `WKWebsiteDataStore.default()` 会持久化 Cookie；**不要用临时 DataStore 存会话**，否则切后台/重启要重新 PIN。不同主机的 Cookie 按域名分隔；同域名的两台主机需单独处理（详见 [04](04-app-architecture-design.md)）。
- **WKWebView 的其它设置**：`javaScriptEnabled = true`（DSH 必需）；处理 `runJavaScriptAlertPanelWithMessage` 等 WKUIDelegate（DSH 可能弹审批/确认框）；实现 `WKDownload` / `websiteDataStore`；`allowsBackForwardNavigationGestures` 打开；`WKNavigationDelegate` 处理 `decidePolicyFor navigationAction` 只允许配置过的 host（见 04）。
- **文件上传**：DSH 的附件上传依赖 `<input type=file>`；WKWebView 要确实允许（iOS 14+ 默认支持）。
- **新窗口 / target=_blank**：DSH 可能打开新标签，`createWebViewWith` 要处理（用同一 WebView 加载或外部打开确认）。
- **JS 弹出框**：不要静默吞掉 alert/confirm；DSH 的审批很可能依赖。

### 1.6 签名、真机、测试

1. Xcode → Settings → Accounts 登 Apple ID；选中工程 → Signing & Capabilities → Team 选你的 Team，自动生成 provisioning profile。
2. 真机：打开开发者模式（Settings → Privacy & Security → Developer Mode），USB 连接后 Trust 电脑；首次运行信任开发者证书。
3. 免费账号能练习但 7 天过期；**长期测试用付费计划 + TestFlight**。
4. **TestFlight**（[官网](https://developer.apple.com/testflight/)）：内部测试员最多 100 位（须是 App Store Connect 团队成员）；外部测试员最多 **10,000** 位，需要 **Beta App Review**（首次对外前）；可同时测多个构建。内部测试不需要外部 Beta App Review，通常是最快的自测/朋友测试渠道。
5. 正式的 App Store 提审：
   - 填写 App 隐私（App Privacy）与隐私政策 URL；
   - 年龄分级、类别、截图（各尺寸）、预览、支持 URL、营销 URL；
   - **审核备注**：写清怎么连一台 Demo 主机（URL + 临时 PIN）、为什么用 WebView、App 做了什么原生功能、数据如何保存；
   - 出口合规、内容版权声明；
   - 中国大陆发行：通常需完成**工信部 APP 备案**（App备案 / ICP 备案相关流程），请按当时法规和 Apple 的提示办（[beian.miit.gov.cn](https://beian.miit.gov.cn/)）。
6. 需要的文档/材料：隐私政策、用户协议（可简短）、技术支持页面、App 图标（1024×1024，无透明）、截图、应用描述、关键词、审核联系人。

### 1.7 必须知道的审核风险

**4.2 Minimum Functionality**（[App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) 原文，2026-12-26 抓取）：

> "Your app should include features, content, and UI that elevate it beyond a repackaged website. If your app is not particularly useful, unique, or 'app-like,' it doesn't belong on the App Store. ..."

**4.2.7 Remote Desktop Clients**（同上）：

> "If your remote desktop app acts as a mirror of specific software or services rather than a generic mirror of the host device, it must comply with the following: (a) The app must only connect to a user-owned host device that is a personal computer or dedicated game console owned by the user, and both the host device and client must be connected on a local and LAN-based network. (b) Any software or services appearing in the client are fully executed on the host device, rendered on the screen of the host device, and may not use APIs or platform features beyond what is required to stream the Remote Desktop. (c) All account creation and management must be initiated from the host device. (d) The UI appearing on the client does not resemble an iOS or App Store view ... (e) Thin clients for cloud-based apps are not appropriate for the App Store."

**这对本项目意味着什么**

- 基于 WebView 的「浏览器套壳」是 4.2 的重点关注对象。**必须让 App 有实打实的原生功能**：设备簿、多设备切换、扫码配对、凭据加密存储、端点 failover、App 锁、iPad 快捷操作等。这些在 [02](02-feature-inventory-and-requirements.md) 里已作为 P0/P1。
- Apple 对「远程桌面」有专门条款 4.2.7：本 App 不提供通用远程桌面 / 云串流，而是**连接用户自己的开发主机，打开在主机上运行的服务**。审核备注中要说明这一点；它的 (a) 写明客户端与主机需在 local/LAN-based 网络，**公网隧道能力有被审核质疑的可能**（请如实呈现产品逻辑，不要把它包装成绕过限制的方式）。
- 审核员**不可能连上你的局域网**。必须准备：公网可达的 Demo 主机（推荐 **Named Tunnel + 固定域名**，临时 PIN），并写入审核备注；必要时再附一段 30 秒的演示视频。
- 不要做「浏览器 + 地址栏」的通用浏览器（会变成别的审核问题）；WebView 只能打开已添加的主机。
- 提前准备 **英文审核备注**（见 [04 §13 模板](04-app-architecture-design.md#13-审核备注模板英文)）。
- **免责声明**：以上是工程视角的风险提示，不是法律意见；提审前以最新指南为准。

### 1.8 iOS 前置清单（勾选）

- [ ] Mac（macOS 可运行 Xcode 27.x）、装好 Xcode 27.3+，完成首次启动；装模拟器 Runtime
- [ ] Apple Account + 2FA；确认是否加入 Apple Developer Program（99 USD/年）
- [ ] 在 Apple Developer / App Store Connect 注册 Bundle ID、创建 App 记录
- [ ] 一台 iPhone +（最好）一台 iPad 真机
- [ ] 准备 Demo 主机（named tunnel 固定域名 + PIN）、审核说明与隐私政策 URL
- [ ] 规划好 App 图标、截图、描述与真正的原生功能（不只有 WebView）
- [ ] 如在中国大陆上架：完成 App 备案等监管手续
- [ ] 阅读最新 Upcoming Requirements / App Review Guidelines

---

## 2. HarmonyOS

### 2.1 硬件与系统（官方 DevEco Studio 系统要求）

华为开发者联盟 [DevEco Studio 官方页](https://developer.huawei.com/consumer/cn/deveco-studio/)（2026-12 抓取解码页面数据）：

- **macOS**：X86：11 / 12 / 13 / 14 / 15 / 26；ARM：12 / 13 / 14 / 15 / 26；**8 GB 以上内存**，**100 GB 以上磁盘**，1280×800 以上分辨率。
- **Windows**：Windows 10 / 11 64 位；**16 GB 以上内存**；100 GB 以上磁盘。
- 内含：手机 / 折叠屏 / 平板等多设备模拟器、设备投屏、Profile / 性能工具、Code Scanner；另有 HARMONYOS DevEco Code / DevEco CLI（官网页也给出 npm 包 `@deveco/deveco-code@stable`、`@deveco/deveco-cli@stable`；是否使用 CLI 不是必须）。
- 当前这台 Mac 未安装 DevEco Studio。需要在官网下载对应平台版本（macOS arm64）。

### 2.2 账号与上架

- 需要一个**华为开发者账号**（[华为开发者联盟](https://developer.huawei.com/consumer/cn/)），并完成**实名认证**（个人或企业；企业认证需要的材料更多）。
- 要在 **AppGallery Connect (AGC)** 创建应用：包名（`bundleName`，例如 `com.kidbird.dshpocket`）、App 名称、类别、语言等。
- **HarmonyOS NEXT 不再兼容 Android APK**：应用需要使用华为提供的签名与分发渠道；终端用户主要通过**华为应用市场**安装。
- **App 备案**：在中国大陆提供互联网信息服务需要备案。上架华为应用市场前按平台指引完成 App 备案（通常通过工信部备案系统/华为提供的入口），并准备隐私政策、权限说明等。
- 软件著作权（软著）不是每个项目的硬性要求，但部分应用市场活动/合规场景会用到；按需办理。
- 企业主体上架需要：营业执照、法人信息、对公打款验证等（以华为当时流程为准）。

### 2.3 工具链与版本

- **DevEco Studio**：官网 2026-12 抓取时给出 DevEco Studio 6.0.1，支持 **HarmonyOS 6.0.1（API 21）**；HarmonyOS 5.0 对应 API 12 一带。
- 安装 DevEco Studio 后在 **SDK Manager** 安装对应 API 的 SDK（HarmonyOS SDK / JS SDK / Previewer / Simulator）。创建工程时选择 **Stage 模型 / ArkTS** 应用。
- 工程关键文件：
  - `AppScope/app.json5`：bundleName、versionCode/versionName、icon、label；
  - `entry/src/main/module.json5`：`abilities`、`requestPermissions`、skills、metadata；
  - `entry/src/main/ets/...`：ArkTS 页面（`@Entry @Component` 等）；
  - `oh-package.json5`、`hvigorfile.ts`：依赖与构建配置。
- **最小 SDK 建议**：首版以 **HarmonyOS 6.0.1 / API 21** 为基线（与你当前下载的 DevEco 6.0.1 一致），部分用户想覆盖 HarmonyOS 5（API 12）则要逐个确认 ArkWeb API 是否可用；**在真机上验证后再决定**。
- 模拟器：DevEco 自带各设备模拟器；**模拟器不能完全代表手机在 EasyTier 专网 / 真机 Wi-Fi 下的网络行为**，要真机测。

### 2.4 权限与 ArkWeb 配置

`module.json5` 里要声明：

| 权限 | 说明 |
| --- | --- |
| `ohos.permission.INTERNET` | 必需，system_grant（安装即授予） |
| `ohos.permission.CAMERA` | 若用相机扫码；user_grant，需要在运行时向用户申请 |
| `ohos.permission.GET_NETWORK_INFO` | 可选：判断网络状态、展示离线提示 |
| （可选）`ohos.permission.VIBRATE` | 可选：操作反馈 |

注意：

- **明文 HTTP**：LAN / EasyTier 的 URL 是 `http://…:3081`。HarmonyOS 在 API 9+ 默认禁止明文网络（`cleartextTrafficPermitted` 默认 false）。需要在 `module.json5` 的 metadata 引用一份网络安全配置（如 `ohos.net.network_security_config` → 资源 `profile:network_config`），对你要访问的地址放通 cleartext；**只放通必要的 IP/域名，别全局关闭**. 具体字段名随 API 版本有差异，写代码时以官方「网络安全管理」文档为准。
- **ArkWeb**：`<Web src=... controller=...>` 组件；需要通过 `WebviewController` 打开 JS、DOM storage、Database、文件选择等（如 `javaScriptAccess(true)`、`domStorageAccess(true)`）。要处理 `onPageBegin` / `onPageEnd` / `onErrorReceive` / `onHttpErrorReceive`、`onShowFileSelector`（附件上传）、`onSslErrorEventReceive`（按系统验证策略处理，不给用户「永久忽略」的全局开关）。
- **Cookie**：ArkWeb 的 `webview.WebCookieManager` 负责 Cookie 存取；使用默认（持久）存储以保留 30 天 Cookie。退出/清除数据时用 `removeAllCookies` 的接口。
- **二维码**：用华为 **Scan Kit**（`@kit.ScanKit`）的扫码能力，或系统相机/图片识别；要申请相机权限与系统能力声明。`scanBarcode` 支持从图片识别。
- **安全存储**：用 **Asset Store Kit**（`@kit.AssetStoreKit` / `asset`）保存 PIN；或使用系统提供的密钥库相关能力。不要用 preferences 明文存 token。
- **返回手势**：页面返回用 `WebviewController.backward()`（先判断 `accessBackward()`）；到根页面再退出 Ability。
- **App 锁**：可使用系统生物识别能力（`@kit.UserAuthenticationKit` / `userAuth`）或 App 自定义密码。
- **后台**：鸿蒙同样不要依赖后台 WebSocket 保活；回到前台重新加载/刷新即可。

### 2.5 签名与真机调试

1. DevEco Studio → 右上角登录华为开发者账号。
2. 打开工程 → **File → Project Structure → Signing Configs** → 勾选 **Automatically generate signature**；IDE 会引导在 AGC 创建应用并生成调试证书/Profile。
3. 真机：Settings → About → 连续点版本号进入开发者模式；打开「USB 调试 / 无线调试」；DevEco 识别设备后运行。
4. 发布：AGC 创建正式应用 → 生成发布证书（.cer）、Profile（.p7b）→ 在 DevEco 配置 release 签名 → Build → 生成 `.app`（APP 包）→ 在 AGC 提交审核；或通过「邀请测试」给测试用户。
5. AGC 上架需要：隐私政策、隐私声明、权限使用说明、应用图标、截图、软件包（HAP/App）、App 备案号等；审核周期通常从数小时到数日。

### 2.6 鸿蒙前置清单（勾选）

- [ ] 华为开发者账号 + 实名认证
- [ ] 安装 DevEco Studio 6.0.1（macOS arm64）+ SDK（API 21/HarmonyOS 6.0.1）
- [ ] 一台 HarmonyOS NEXT 真机（手机/平板）用于真机调试
- [ ] AGC 应用记录 / 包名预留
- [ ] 规划 ArkWeb 权限、明文网络配置、Scan Kit、Asset Store Kit 的使用
- [ ] 隐私政策、App 备案、上架素材
- [ ] 若需覆盖 HarmonyOS 5：逐项验证 API 兼容性

---

## 3. 网络前置条件（App 之外的）

### 3.1 三选一：LAN / EasyTier / Cloudflare

| 路径 | 需要准备 | 对 App 的要求 |
| --- | --- | --- |
| 同 Wi-Fi LAN | 手机与主机在同一局域网；主机防火墙放行 3081；路由器没开 AP 隔离 | 访问 `http://<lan-ip>:3081`，需本地网络权限（iOS）；系统会弹本地网络授权 |
| EasyTier 专网 | 主机安装 EasyTier 并加入你的网络；手机能加入同一 EasyTier 网络 | 访问 `http://<EasyTier IP>:3081`。App 不内置 EasyTier |
| Cloudflare | 有 Cloudflare 账号 / 域名（Named；Quick 不需要自己的域名）；主机运行 cloudflared（插件自动下载） | 访问 `https://...`，无需本地网络权限 |

### 3.2 EasyTier：手机端是关键变量

EasyTier README（2026-12 抓取）的「Cross-Platform」列表是 **Win / macOS / Linux / FreeBSD / Android**，**未列 iOS 与 HarmonyOS**。可用的手机接入方式：

- **iPhone/iPad**：EasyTier 支持内置 **WireGuard Portal** 服务。在 EasyTier 节点上启用 portal 后，用 App Store 的官方 WireGuard 客户端导入配置，即可作为客户端访问整个 EasyTier 网络（README 的 `WireGuard Integration` 一节；示例命令 `easytier-core --vpn-portal wg://0.0.0.0:11013 --vpn-portal-private-key "$(wg genkey)" --vpn-portal-client phone=10.144.144.3`，再用 `easytier-cli vpn-portal` 导出客户端配置）。**注意：这要求在主机/节点侧启用 WireGuard Portal 并给手机分配一个地址，属于网络配置前置。**
- **HarmonyOS**：目前没有官方 EasyTier 客户端在 README 平台列表里。社区有第三方 HarmonyOS 应用（例如 GitHub 上的 EasyTier-ArkTS / ZeroTier-HarmonyOS 相关项目，见 [06](06-risks-decisions-open-questions.md) 的链接），但**不是官方保证**，需要自行评估安全与可用性；另一条路是不走 EasyTier，走 Cloudflare Named Tunnel。
- 也可以把 iPhone 的 WireGuard 连接与「局域网访问」组合：EasyTier 默认网段（如 `10.126.126.0/24`）会被 dsh-pocket 判为 **LAN**，所以手机上使用 **LAN PIN** 而不是公网 PIN。App 应按「专网端点」标为 LAN 类。

> 结论：**不要让「手机必须装 EasyTier」成为 App 上线的阻塞项**。App 把 EasyTier 地址当普通 URL 即可；能否连接取决于手机侧的网络前置，App 只负责「可达性测试、端点切换、错误提示」。

### 3.3 Cloudflare 的前置

- **Quick Tunnel**：需要主机能访问 `github.com`（下载 cloudflared）和 Cloudflare 网络；不需要域名或账号。URL 临时、会变；适合快速验证。
- **Named Tunnel**：需要 Cloudflare 账号 + 一个在 Cloudflare DNS 管理的域名 + 创建 tunnel token。在 Zero Trust Dashboard → Networks → Tunnels 创建 tunnel，Public Hostname 的 Service 指向 `http://127.0.0.1:3081`（因为 cloudflared 与 dsh-pocket 在同一主机）。把 token 填进 dsh-pocket 设置页的 Named Tunnel。
- Cloudflare 的 **Access**（Zero Trust 的登录策略）是可选的额外一层，不是 dsh-pocket 的认证替代品；如启用，WebView 会走 Cloudflare Access 的登录页，需要另外处理。
- HTTPS 证书由 Cloudflare 边缘提供；**主机本地仍是 HTTP**（cloudflared ↔ dsh-pocket 是 loopback，不需要 TLS）。
- 公网暴露的安全注意：Named Tunnel 固定域名时，**不要关闭 dsh-pocket 的 PIN**；Quick 模式自动轮换 PIN 是默认保护；自定义 PIN 时请用强密码。

---

## 4. 其它容易漏的前置条件

- **演示/审核用主机**：一台执行长开机的设备 + 固定域名 + 临时 PIN；审核员从公网访问。要能在没有你现场操作的情况下可用。
- **隐私政策与技术支援页**：可以是一个静态网页；没有它不能上架。
- **App 图标**：需要 1024×1024 的源；Xcode 会用 Asset Catalog 自动生成各种尺寸。
- **截图**：审核要提供各设备尺寸（至少 iPhone；上架 iPad 还要 iPad 截图）。
- **隐私清单 / 第三方 SDK 声明**：首版尽量不引三方 SDK；如用，按平台要求申报。
- **许可证兼容**：dsh-pocket 是 GPL-2.0，移动端适配 CSS 来自 MIT 的 dsh-web-mobile。App 的源代码许可证需要你自己决定；**若分发修改过的 GPL 代码（例如把 dsh-pocket 的代码打进 App），需遵守 GPL 的源码提供义务**；App 作为独立客户端通过 HTTP 与插件通信通常不构成 GPL 的「衍生作品」，但请就分发场景自行确认或咨询专业人士。
- **当前机器的状态**（2026-12-26 实测）：macOS 27.4 arm64；Node v24.24.0；`xcodebuild` 不可用（未装 Xcode）；未装 DevEco Studio；`npm test` 的依赖可安装。想开始写 App，**第一步是安装 Xcode 与 DevEco Studio**，以及准备两个开发者账号。

---

## 5. 参考来源（均 2026-12-26 抓取）

- Apple Upcoming Requirements：<https://developer.apple.com/news/upcoming-requirements/>
- Apple App Review Guidelines（4.2 / 4.2.7）：<https://developer.apple.com/app-store/review/guidelines/>
- Apple Developer Program 会员与定价：<https://developer.apple.com/programs/whats-included/>
- Apple Developer Program 报名要求：<https://developer.apple.com/programs/enroll/>
- Apple Xcode Releases（Xcode 27.3，2026-12-14）：<https://developer.apple.com/news/releases/>
- Apple TestFlight：<https://developer.apple.com/testflight/>
- Apple Unlisted App Distribution：<https://developer.apple.com/support/unlisted-app-distribution/>
- DevEco Studio 官方页：<https://developer.huawei.com/consumer/cn/deveco-studio/>
- 华为开发者联盟：<https://developer.huawei.com/consumer/cn/>
- EasyTier README：<https://github.com/EasyTier/EasyTier>
- 工信部备案系统：<https://beian.miit.gov.cn/>
- dsh-pocket 仓库：<https://github.com/kidbird/dsh-pocket>
