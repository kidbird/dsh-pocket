# 02 · 插件功能清单与 App 需求规格

> 目的：先如实列出「现在的插件到底能做什么」，再把它翻译成移动端 App 要交付的功能。
> 标注：**[现状]** = 已在 v2.13.4 实现；**[App]** = 本次新增、目前不存在；**[P1/P2]** = 建议优先级。
> 需求优先级：**P0** = 首个可用版本必须有；**P1** = 首个发布后尽快；**P2** = 可后置。

## 1. 产品定位与用户故事

**一句话：把多台运行 DSH 的电脑，收进手机里的一个「设备簿」；点一下就能连上那台电脑的 DSH，继续工作。**

用户故事（按重要性）：

| ID | 故事 |
| --- | --- |
| US-1 | 我是多台电脑的 DSH 用户。我打开 App，看到全部设备（在线/离线/最近使用），点其中一台就进入它的 DSH 会话。 |
| US-2 | 我给家里电脑派一个任务，切到公司电脑看一下进度，再切回来；两边的会话都还在，不需要重新登录。 |
| US-3 | 我在外面（4G/5G）用域名访问主机；回到家（同一 Wi-Fi）用局域网地址。同一台设备在两条网络路径下都能用，App 会记住哪条能用。 |
| US-4 | 我有一套 EasyTier 自组专网，手机连上专网后，用专网 IP 访问主机。 |
| US-5 | 我换手机 / 重装 App 后，只要有 PIN（或重新扫码），就能找回所有设备。 |
| US-6 | 我在手机上给某台设备「下发任务」：手选设备，说一句话，剩下的和电脑上一样（新建会话 / 续聊、看流式输出）。 |
| US-7 | 认证不能被绕过：除非主机关掉了 LAN 认证，否则同网段的人也必须输入 PIN；公网一定需要 PIN。 |
| US-8 | 我点 App 里一条链接不会莫名打开危险网站；所有 WebView 访问都被限制在我添加过的主机。 |
| US-9 | 我期待 iPad 上用得舒服（分屏/键盘），鸿蒙手机上也能获得与 iOS 对等的能力。 |

## 2. 插件当前全部功能（事实清单）

> 这一节是对 v2.13.4 的完整盘点。每一条都有源码或 README 依据；架构细节在 [01](01-architecture-and-principles.md)。「对 App 的含义」是括号里的简述。

### 2.1 访问与认证

| 编号 | 功能 | 现状与行为 |
| --- | --- | --- |
| F-A1 | **自动启动本地代理** | 安装插件即自动在 `0.0.0.0:<port>` 启动，默认 3081，端口占用时向后顺延最多 9 个。代理转发到 DSH 的 loopback 端口（默认 3080；可用 `DSH_POCKET_UPSTREAM_HOST` 指定上游 host）。 |
| F-A2 | **局域网访问地址与二维码** | 设置页显示 `http://<lan-ip>:<port>/`、二维码以及多个候选 IP；二维码由 `qrcode` 生成。LAN 二维码里的链接带 `?token=<LAN PIN>`。 |
| F-A3 | **LAN IP 选择** | 自动按网卡类型打分（优先物理网卡，避开虚拟/VPN），支持 blacklist（按网卡名或 IP 屏蔽）与手动 `lanIpOverride`；WSL 下解析 Windows `ipconfig` 的 IP。 |
| F-A4 | **LAN 总开关** | `lanEnabled`（默认 true）。关闭后，非 loopback、非公网 Host 的请求直接被拦截为 403；loopback 与公网通道不受影响。 |
| F-A5 | **LAN 认证开关与 LAN PIN** | `lanAuthEnabled`（默认 true）控制 LAN/loopback Host 是否要 PIN；LAN PIN 是独立的 8 位随机数，存 `token-lan`，可在设置页一键刷新（旧 PIN 立即失效）。 |
| F-A6 | **公网 PIN** | 另一个 8 位随机数（CSPRNG），存 `token`；Quick Tunnel 每次就绪时自动轮换（未自定义时）。公网 Host 永远需要 PIN。 |
| F-A7 | **自定义 PIN** | 公网 / LAN 各自可设 8–64 位字母数字；设了就不再自动轮换；可清除回自动。 |
| F-A8 | **网页登录 + 持久 Cookie** | 未通过认证时返回 HTML 登录页；`POST /pocket-login` 提交 `token` 字段；成功后种 `HttpOnly` Cookie，Max-Age 30 天；`?token=PIN` 也可直达并自动种 Cookie。Cookie 值 = `sha256(PIN:sessionKey)`，sessionKey 每进程随机。 |
| F-A9 | **防暴力与防伪造** | 每 IP 60s 内 5 次失败锁 60s；全局 50 次失败锁 30s。Host 分类 + 源地址取严（防 Host 伪造、防 Cloudflare 回连被误当 loopback）。不信任 `x-forwarded-for`，只在 socket 来自本机时信 `cf-connecting-ip`。 |
| F-A10 | **DSH 自身的登录握手** | 代理从 `webserver/entry-url` 取 DSH launch token，自动把无 Cookie 的页面导航送进 DSH 的登录流程；把 3xx 改成 200+meta refresh（Safari Cookie 兼容），3 次/分钟上限防死循环。用户无需知道这层。 |
| F-A11 | **重置/刷新凭据** | 设置页可重置 Pocket（清设置文件、重置 PIN）；`pocket.reset` 先停公网隧道；`token.lanRefresh` 刷新 LAN PIN。 |
| F-A12 | **桌面安全门提示** | Desktop 版 DSH 有 browser-access gate：代理把它的 403 text/plain 改写成中文说明页；桌面模式不注入移动适配。 |

### 2.2 公网通道（Cloudflare Tunnel）

| 编号 | 功能 | 现状与行为 |
| --- | --- | --- |
| F-B1 | **Quick Tunnel（开箱即用）** | 一键启动 cloudflared → 分配 `*.trycloudflare.com` → 二维码 + URL → 自动轮换公网 PIN。首次必须勾选免责声明（服务端校验 `disclaimer === true`）。 |
| F-B2 | **Named Tunnel（固定域名）** | 用户填 Cloudflare Tunnel token 与自述 hostname；cloudflared 以 token 运行。域名路由在 Cloudflare 控制台配置，插件不代配；hostname 只用于展示。 |
| F-B3 | **cloudflared 自动下载/复用** | 解析顺序：`DSH_POCKET_CLOUDFLARED` env → PATH → `$DSH_HOME/dsh-pocket/bin/` 缓存 → 下载。多镜像（GitHub / ghproxy / gh.ddlc / gh-proxy / macOS tuna bottle）、8 段并行下载、up to 120s 超时、chmod + 校验；macOS .tgz、Windows .exe、Linux 可执行。 |
| F-B4 | **启动前清理代理环境** | 启动 cloudflared 时删除 HTTP(S)_PROXY / ALL_PROXY / NO_PROXY（大小写）等环境变量，避免 cloudflared 被自己的代理 env 绕进死路。 |
| F-B5 | **就绪判定** | 起 tunnel 后启动一个 loopback metrics 端口，调用 `/ready` 检查 `readyConnections > 0`；named 模式看 `Registered tunnel connection`；超时 30s。 |
| F-B6 | **隧道健康自愈** | 20s 检查一次；连续 3 次失败后自动重启；指数退避（5/15/30/60/120s，最多 5 次）；稳定 10 分钟后清零重试预算。 |
| F-B7 | **重启后自动恢复** | 打开隧道会写 `tunnel-auto.json`；DSH 重启后 `restoreTunnelIfNeeded()` 恢复。 |
| F-B8 | **隧道状态** | 状态阶段：idle/starting/registering/downloading/ready/error/restarting；health 字段（readyConnections、连续失败数、已重启次数等）在设置页展示。 |

### 2.3 Web 玩家（客户端注入的移动适配与运行时补丁）

| 编号 | 功能 | 现状与行为 |
| --- | --- | --- |
| F-C1 | **移动布局** | viewport 宽度 ≤1023 时自动进入移动布局；可用 URL 参数 `?dsh-layout=desktop|mobile|auto` 强制，选择存 localStorage。 |
| F-C2 | **抽屉式侧边栏** | 窄屏下侧栏变为滑出抽屉；提供「导航开关」按钮（conversation 头部）；移动抽屉里包含会话日志下载入口。 |
| F-C3 | **可选右侧栏** | `mobileRightbarEnabled`（默认 true）控制是否提供「右边栏」的移动抽屉入口。 |
| F-C4 | **软键盘 Enter = 换行** | 触屏设备上，composer 里普通 Enter 被影子成 Shift+Enter，只换行不误发送；输入法组合中、候选菜单高亮时不干预。 |
| F-C5 | **状态栏/安全区适配** | `viewport-fit=cover` + safe-area-inset、theme-color 跟随主题；抑制旧 iOS 双击缩放，保留 pinch zoom（touch-action: manipulation）。 |
| F-C6 | **文件/预览入口（条件提供）** | 文件浏览入口依赖宿主安装 dsh-web-ui 的 aionui explorer 列；官方 DSH 没有该列时自动隐藏入口，避免死按钮。aionui preview sheet 的打开/关闭标记与动画兼容。 |
| F-C7 | **运行时补丁** | 代理向 HTML 注入：`crypto.randomUUID`、`AbortSignal.any`、`Promise.withResolvers` 等 polyfill + transport shim（让远程页面相信自己可以调本机能力）。非安全上下文/远程访问时保证 DSH Web 功能可用。 |
| F-C8 | **压缩** | 对 HTML/JSON/text 做 br（q6）/gzip 后处理；对 HTML 注入时要求上游不压缩，HTML 大小不受限。 |
| F-C9 | **WebSocket 透传 + 死链检测** | DSH 的 `/api/remote.mux` 等 WS 原样透传；被动 30s 心跳计数，连续 8 个周期没有浏览器→上游数据即清理死链（不往透传 socket 写 ping）。 |
| F-C10 | **多语言** | 设置页与移动适配文案：简体中文 / English / 日本語。 |

### 2.4 设置页、运维与发布

| 编号 | 功能 | 现状与行为 |
| --- | --- | --- |
| F-D1 | **设置页** | DSH 设置里一个 section：状态、二维码、PIN 查看/复制/自定义、LAN 开关、LAN 认证开关、右栏开关、高级设置；每 3s 刷新 status。 |
| F-D2 | **版本与更新** | 每 5 分钟查 npm registry 的 latest；「更新并重启」会执行 `dsh plugin --profile … update dsh-pocket --latest -w`（180s 超时）再重启；重启提示会落盘，下次 UI 加载时显示。 |
| F-D3 | **重启 DSH** | `pocket.restart` 用 detached helper 等端口 + SIGTERM 当前进程；Electron 桌面宿主不支持时返回明确错误。 |
| F-D4 | **可配置项** | proxy 端口、cloudflared 路径、`lanIpOverride`、blacklist、`lanEnabled`、`lanAuthEnabled`、`mobileRightbarEnabled`、`publicPinCustom`、`lanPinCustom`、`tunnelMode`、`tunnelToken`、`tunnelHostname`。 |
| F-D5 | **桌面端降级** | 检测 Electron / desktop 环境：不注入移动 shim、显示 advanced 提示、禁用 update/restart。 |
| F-D6 | **CLI** | `bin/dsh-pocket.mjs`：`--public`、`--port`、`--host`、`--pin`(至少 6 位)、`--no-auth`；随机 8 位 PIN、终端二维码。无设置页/无自愈/无 named tunnel。是给不用 DSH 插件的人用的独立入口。 |
| F-D7 | **打包与依赖** | 单 npm 包；运行时仅依赖 `qrcode`；Node ≥22；发布只含 `bin/lib/client` 等（`files` 白名单，不含 `docs/`）。client 由 esbuild 打成一个 bundle，改 client 后须 `npm run build:client`。 |
| F-D8 | **测试基线** | 301 个 node:test 项目，本机隔离 PATH 后 301/301 通过（见 01 §8）。 |

### 2.5 文档里写过但 **main 里没有** 的「三通道」方案

仓库的 [docs/三通道独立管理改造方案.md](../三通道独立管理改造方案.md) 是一份**提案**（基线 v2.10.3；PR1/PR2 在 `feat/per-device-credentials` 分支，2026-09-03；不在 main）。它提议把 LAN / Quick / Named 三条通道的开关与凭据分开，设备凭据用模拟 Argon2id 哈希保存、首次配对需电脑批准、`/dsh-pocket-admin` 仅本机。**当前 main（v2.13.4）仍是「公网共享 PIN + LAN 共享 PIN」模型。** App 设计按现状来；等该方案合入上游再考虑「每设备凭据」。

## 3. 差距分析：App 需要补的正好是「外层」

| 插件现状 | 目标 App 需要补的 |
| --- | --- |
| 单主机、单实例 | 设备簿：多主机 CRUD、排序、标签、在线状态 |
| 单地址（每条通道各自提供） | 同一主机多端点（LAN / 专网 / Quick / Named）、自动/手动选择 |
| 浏览器 | 原生壳：扫码、保存、切换、原生库里存 PIN、可靠的后台态 |
| 每次手动输入 URL | 从二维码一键加设备；规范化 URL 并抽离 token |
| 单 WebView（浏览器标签） | 每主机独立 WebView/数据、切换时保留会话与滚动位置 |
| PIN 是用户记忆的 | Keychain/Asset 加密存储；按端点保存；安全地注入 |
| 没有「设备」概念 | 本地设备 ID、名称、图标、备注、lastSeen |
| 没有快捷入口 | 「发任务」面板（P1，需要小插件扩展） |
| 没有通知 | 任务完成推送（P2，需要 host 插件扩展 + APNs/Push Kit） |

## 4. App 功能需求（FR）

> 以下均为 **待开发**。每条给验收点；P0 是要在第一个可用版本做完的。

### FR-01 设备簿（P0）

- **FR-01.1 扫码添加**：调用相机扫 dsh-pocket 设置页或 CLI 输出的二维码；二维码内容是 `http(s)://host[:port]/?token=<PIN>`；解析出 origin + PIN + 默认方案（https→公网，http→LAN/专网），生成设备草稿，让用户取一个名称后保存；支持从相册选二维码图片。
- **FR-01.2 手动添加**：名称、URL（可带 `?token=`，也可后填）、可选端口、可选 PIN。粘贴分享链接也能识别。
- **FR-01.3 多端点**：一台设备有 1..n 个端点，每个端点：URL、网络类型标签（LAN/专网/Quick/Named/自定义）、PIN 引用（同一主机可沿用 public PIN / lan PIN）、启用状态、最近成功时间。支持「为这台设备添加另一条访问地址」。
- **FR-01.4 设备元数据**：本地生成的 UUID、用户名称、一个颜色/首字图标、备注、排序、创建时间、最近打开时间。
- **FR-01.5 管理**：重命名、排序、编辑端点、复制链接、删除（带确认）、清空该设备 WebView 数据。删除只删本地，不动主机。
- **FR-01.6 状态**：列表展示每个端点/设备的最近访问结果（在线/离线/未验证），但不要因为一次超时就永久标离线；要有「最近一次成功」的时间。
- **验收**：扫一个 LAN 二维码 → 列表出现设备 → 点开可进入 DSH（若本机与主机同网）；杀 App 重开还保留；删除二次确认后消失。

### FR-02 多主机切换（P0）

- **FR-02.1 设备切换入口**：任何时候（设备列表、WebView 顶部/底部）都能打开设备切换器；点另一台立即切换。
- **FR-02.2 每设备独立页面状态**：每台设备一个独立的 WKWebView / Web 组件实例。切换回来时优先保留原页面（不 reload），保留当前 URL / SPA 路由；进程重启后恢复到最后访问的 URL（若地址仍可用）。
- **FR-02.3 任务服务端运行**：切换不等于取消任务；主机上的 DSH 会继续跑。App 回来时自然看到最新状态（通过 DSH 自己的实时通道）。
- **FR-02.4 刷新/重载**：提供刷新按钮；重载不影响主机会话。
- **FR-02.5 快速切换**：长按设备/左滑等手势可加入 P1；首版只要一个明确的切换按钮。
- **验收**：A 设备里打开一个会话，切到 B，再做一次任务，切回 A：A 的对话状态和输入中草稿（若 DSH 保留）仍在；无需重新登录（Cookie 未过期）。

### FR-03 认证保留与凭据保管（P0）

- **FR-03.1 PIN 规则不变**：App 不实现「免 PIN」；由 dsh-pocket 的登录页/`?token=`/Cookie 机制正常通过。**禁止**任何绕过（例如伪造 Host）。
- **FR-03.2 安全存储**：PIN 与设备 URL 中的 token 存入 iOS Keychain / HarmonyOS Asset Store（或等价的安全存储）；不写日志、不写明文 plist/Preferences、不出现在崩溃报告里。
- **FR-03.3 首连登录**：用 PIN 打开 `/?token=PIN`（或让用户到登录页输入）；进入后 App 使用系统 WebView 的正常 Cookie 策略；不主动清除 Cookie。
- **FR-03.4 会话过期处理**：主机重启会使 dsh-pocket Cookie 失效（sessionKey 变了）。App 检测到登录页（HTML 含登录表单 / 401）时：自动用保存的 PIN 重试一次（生成新的 `?token=` 入口 URL）；失败则弹出「输入 PIN」页面。
- **FR-03.5 端点级 PIN**：端点可能使用不同的 PIN（例如 LAN PIN 与 public PIN）。切换端点时使用该端点的凭据；不允许把 A 端点的 PIN 发往另一个未被用户配置的 origin。
- **FR-03.6 手动禁用密码？** 若 `lanAuthEnabled=false`，主机会放行；此时 App 不需要 PIN，可照常保存并连接。App 不提供「忽略认证错误」的选项。
- **FR-03.7 忘记/换 PIN**：登录失败说明错误；不提供猜 PIN 或枚举；主机的限速错误文案原样展示（或友好提示「尝试过多，等待 N 分钟」）。
- **验收**：带 PIN 的 URL 首次进入 → 关闭 App 再开 → 直接看到 DSH（Cookie 尚在）；重启 host 后再开 → App 自动重试或弹 PIN 页，绝不无限白屏。

### FR-04 多路径路由（P0）

- **FR-04.1 端点优先级**：用户可排序端点，默认建议：最近成功 → LAN → 专网 → Named → Quick → 其他。首次没有记录时按添加顺序或用户指定。
- **FR-04.2 自动尝试**：进入设备时先试当前选中的端点；失败（超时/连接拒绝/TLS 失败）后按优先级试下一个，**用户可在加载中取消**。每条尝试有明确超时（建议 3–5 秒连接，加载页面另计）。
- **FR-04.3 不误用凭据**：自动 failover 只在同一台设备**已保存**的端点间进行；不请求、不扫描 LAN 中未知设备；不让 A 的 PIN 去试 B 的 URL。
- **FR-04.4 手动选择**：用户可以在设备详情里固定一个端点（「总是用这个」）、测试可达性、禁用端点。当前用哪条路径在 UI 上可见，可一键换路。
- **FR-04.5 专网/局域网等价**：EasyTier 的 10.x、Tailscale 的 100.64/10 就是普通 http URL，不做特殊判断；不在 App 里嵌 EasyTier SDK。App 只检测「这个地址是否可达」。
- **FR-04.6 Quick URL 变化**：Quick Tunnel URL 重启即变。App 无法自动发现新 URL（除非另一条路径仍可达并在主机设置页读到新 URL）。文档明确告知用户：长期使用选 Named Tunnel；Quick 适合临时，URL 变了需重新扫码/改端点。
- **FR-04.7 TLS**：https 端点只用系统信任验证；自签证书时显示原生确认框（默认拒绝）；不提供全局「忽略证书错误」开关。http 仅允许用户手动确认（提示明文风险）；不自动把 https 降级为 http。
- **验收**：一个设备有 LAN 和云端两个端点；关掉 Wi-Fi 用蜂窝数据 → 自动/手动走云端能打开；回到 Wi-Fi 后下次可用 LAN。

### FR-05 下发任务（P0 复用 DSH Web；P1 快捷入口）

- **FR-05.1（P0）完整对话能力**：WebView 中的 DSH composer 能新建会话、选择工作区、发送文字/附件、看到流式回复、停止生成、权限审批——**这些本来就有**，App 只需要保证 WebView 设置（文件选择、JS、弹窗、下载、新窗口）不破坏它们。
- **FR-05.2（P1）快捷发任务**：设备簿每台设备有一个「发任务」入口 → 弹出一个原生 sheet：目标设备（默认当前）、可选工作区/会话、任务文本 → 提交。提交后进入目标设备的会话页面，文本应已填入 composer 或已发送。
  - **实现前提**：需要一个小型的 host 侧「草稿交接」接口（建议加到 dsh-pocket 的 client 插件或 Web RPC 中），否则只能在 WebView 里通过注入脚本操作 DOM，易碎。**DSH 的会话创建/发送 RPC 是内部 API，必须做 spike 验证，不能直接当成稳定契约写死。**
  - 可选实现路径按优先级：① 若 DSH 有官方「新会话带预填文本」URL/API → 直接采用；② 在 dsh-pocket 加一个受 DSH 认证保护的「draft」RPC，把草稿按 id 存在本机，页面加载后 client 插件取回填入；③ 仅在当前页面注入 JS 填 composer（最后手段，P1 spike）。
- **FR-05.3（P2）** 通知：任务完成/需要审批时向手机推送。需要一个 host 侧的 DSH 事件→推送服务（APNs / 华为 Push Kit），并把设备 token 绑定到主机。插件的三通道提案里有 per-device 凭据的设计可参考，但**目前不存在**。
- **验收（P0）**：在手机 WebView 里的 DSH 对话页，能新建会话、输入、收到流式回复。**验收（P1）**：在设备列表点「发任务」，输入一句话提交后，进入该设备的 DSH 对话并看到这段文本已发出去（或至少出现在 composer）。

### FR-06 iPad 专属（P1）

- 原生支持 iPad 全屏；支持横竖屏；界面不自适应成手机拉伸。
- 支持硬件键盘快捷键（至少 ⌘↩ 提交、⌘R 刷新、⌘1..9 切设备可按需）。
- 分屏 / Stage Manager：至少允许 iPad 上并排显示 App 与其它 App（不强制全屏）。
- 多窗口（同一设备两次打开）可选，P2。

### FR-07 HarmonyOS（P0，与 iOS 对等）

- 设备簿、扫码、凭据保管、多设备切换、WebView 对话、快捷发任务（P1）全部与 iOS 对等。
- 适配鸿蒙手机/平板（ArkUI 响应式布局）；支持系统返回手势（WebView 回退、再退出页面/应用）。
- 遵循 HarmonyOS NEXT 的权限与隐私规范。

### FR-08 App 级设置与安全（P1）

- App 锁：Face ID / 指纹 / 设备 PIN（自选）。
- 一键清空某设备数据 / 清空全部设备；凭据单独清除选项。
- 关于：版本、开源许可证（dsh-pocket GPL-2.0 与 dsh-web-mobile MIT；App 代码的许可证需要单独决定）。
- 诊断：连接诊断信息可复制（**不含 PIN/URL token**）。
- 可选：后台时模糊界面（App Switcher 截图遮盖）。
- **不做**：分析师 SDK、广告 SDK、默认上传日志。

### FR-09 错误、空态与引导（P0）

- 首次启动引导页：3 步讲清「主机需装 dsh-pocket」→「扫码或手动添加」→「PIN 认证」。
- 空列表：引导添加，提供主机端帮助链接与「去 DSH 设置页看二维码」。
- 连接失败：区分「超时（可能不在同一网络/隧道没开）」「拒绝连接」「证书错误」「401/PIN 过期」「dsh-pocket 未启动（非其代理的响应）」。提供「换一个端点」「重试」。
- 没有网络：直接提示，不要陷入无限 loading。

## 5. 非功能需求（NFR）

| 编号 | 类别 | 要求 |
| --- | --- | --- |
| NFR-01 | 安全 | PIN/Token 存系统安全存储；日志脱敏；不记录 WebView URL query（含 token）；App 换设备时只访问已添加 origin；默认禁用任意 URL 导航（外链用系统浏览器打开需确认） |
| NFR-02 | 安全 | 不绕过 dsh-pocket 认证；不修改 Host 头；不关闭 TLS 验证；不默认信任自签证书 |
| NFR-03 | 性能 | 冷启动到设备列表 < 2s（不含网络）；切换已存活设备 < 500ms；首次加载 DSH 页面依赖主机/网络，不设硬指标但要有进度 |
| NFR-04 | 稳定 | WebView 进程崩溃自动恢复到最后 URL；网络中断有重试与退避；App 进入后台不断开主机侧任务 |
| NFR-05 | 兼容 | iOS/iPadOS ≥ 目标版本（建议 17）；HarmonyOS API ≥ 目标版本；DSH 0.3.x + dsh-pocket ≥ 2.13.4 为基线 |
| NFR-06 | 无障碍 | Dynamic Type / 字号、VoiceOver / 读屏、色彩对比；触控目标 ≥ 44pt(iOS) / 合适尺寸（鸿蒙） |
| NFR-07 | 本地化 | 首版中文（简体）为主，预留英文字符串表（iOS String Catalog / 鸿蒙 resources）；不要硬编码 |
| NFR-08 | 体积 | 原生壳不引入大 SDK；QR 扫码优先用系统能力（iOS AVFoundation / 鸿蒙 Scan Kit） |
| NFR-09 | 隐私 | App Store 隐私标签：无数据收集（或明确列出诊断可选）；不收集地理位置 |
| NFR-10 | 后台 | iOS 不依赖后台维持 WebSocket；HarmonyOS 同。任务在主机执行，App 回前台重连即可 |

## 6. 验收场景（建议写进测试计划）

1. **LAN 扫码**：主机与手机同一 Wi-Fi → 扫 LAN 二维码 → 设备出现 → 打开 → 无需手动输入就进入 DSH（若 lanAuth 开启，App 用二维码里的 PIN）；Cookie 过期后自动提示。
2. **多设备**：添加 2 台（A LAN，B EasyTier）→ 列表都在 → A 里打开会话 → 切 B → 发任务 → 切 A → A 页面未 reload。
3. **公网**：Wi-Fi 关掉 → 具名隧道域名可用（https、PIN 有效）；Quick 隧道启动后旧 PIN 自动失效需重新取新链接（说明文案）。
4. **认证负面**：错误 PIN × 5 → 看到限速；正确 PIN 也要等锁定结束（受主机策略约束）。LAN 认证关闭后能直接进入（只要主机设置如此）。
5. **重启**：重启主机上的 DSH → App 里 A 设备页面刷新后自动重新握手成功，或者弹出 PIN 输入（二者都可接受，但不能白屏）。
6. **端点失败切换**：A 设备 LAN 端点不可达（拔 Wi-Fi）→ 自动切到公网并成功。
7. **配对错误**：扫别的普通二维码 → 提示不是 dsh-pocket 链接，不添加设备。
8. **iPad**：分屏 + 键盘；旋转后页面不崩；切换设备快捷可用。
9. **鸿蒙**：同 1–5 的等价流程；返回手势正确（先网页后退，再退出）。

## 7. 明确不属于本次范围

- 重写 DSH 的聊天、会话、终端、文件、Agent 编排逻辑。
- 做一个新的多用户账号/团队权限系统（除非未来升级为 per-device credentials）。
- 在 App 内管理 Cloudflare 账号、自动配 DNS。
- 把 EasyTier 内置到 App；替代它的组网。
- 远程桌面式屏幕串流（这是 Web 操作，不是像素级远程桌面）。
- 与 dsh-pocket 无关的网页浏览。
