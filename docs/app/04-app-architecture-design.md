# 04 · App 架构设计草案

> 状态：设计稿，**当前仓库只有文档，没有 App 代码**。实现时可以调整，但改动应回到本文记录理由。
> 设计依据：[01 现状](01-architecture-and-principles.md)、[02 需求](02-feature-inventory-and-requirements.md)、[03 前提](03-platform-prerequisites.md)。

## 0. 设计原则

1. **不重做 DSH。** 会话、Agent 循环、终端、文件、审批全部留在 DSH Web；App 只提供「原生入口 + Web 容器 + 设备管理」。
2. **不绕过 dsh-pocket 的认证。** PIN 登录、Cookie、Host 分类、限速都由现有插件决定；App 不自造认证，也不伪造 loopback。
3. **原生能力用在刀刃上**：设备簿、快速切换、扫码、安全存储、离线/可达性、App 锁。聊天界面不重画。
4. **协议尽量少且向前兼容。** P0 只依赖稳定的公开入口：`/?token=<PIN>`（已存在）；任何新 host 能力（快捷任务）都作为可选的 P1，并带降级路径。
5. **隐私默认**：没有账号体系、没有遥测、没有第三方 SDK、日志不含 token。
6. **两个平台功能对等，代码不强行共享。** 共享的是设计、模型约定与测试用例，不共享 UI 实现。

## 1. 关键技术决策

| 编号 | 决策 | 理由 |
| --- | --- | --- |
| D-01 | iOS：SwiftUI + WKWebView；HarmonyOS：ArkTS/ArkUI + ArkWeb `Web` | 两端最稳的 Web 容器；复用 DSH Web；不需要维护一套跨端 UI 框架 |
| D-02 | App 内**不内置**第二个 DSH 客户端协议层 | DSH 的内部 API 随版本变化，dsh-pocket 已有「移动 Web」；重写属于重复造轮子 |
| D-03 | 设备簿、设备状态、端点配置 **只存在 App 本地** | 现有 host 不提供多设备注册接口；本地数据零同步风险 |
| D-04 | PIN 存 iOS Keychain / HarmonyOS Asset Store；元数据存本地文件（则如 SwiftData、preferences 或 JSON/数据库）| 凭据与普通数据分开；备份到 iCloud 时 Keychain 可按策略处理 |
| D-05 | 每条 **端点** 各自绑定凭据（PIN）| 同一主机 LAN 和公网 PIN 不同，Quick 轮换 PIN；必须支持 |
| D-06 | 端点失效 failover；**认证失败不自动 failover** | 避免错误 PIN 撞限速；认证问题是用户能解决的，不应偷偷换路 |
| D-07 | App **不自动发现** 局域网主机 | 没有 mDNS 服务；扫描未知设备会带安全与权限风险。首版只扫码/手输 |
| D-08 | WebView **只允许已添加主机的 origin** | 防止被恶意链接当成通用浏览器；外部链接需用户确认后交系统浏览器 |
| D-09 | 「下发任务」P0 = 使用 DSH 自带输入框；P1 = 需要 host 侧小扩展的 draft handoff | 前者现在就有，后者不得破坏兼容性 |
| D-10 | 应用代码放在本仓库的 `apps/ios`、`apps/harmony`；插件源码 `lib/`、`client/` 不因 App 改动 | 插件继续 merge 上游；App 是 fork 自有代码；npm `files` 白名单不会打包 apps |
| D-11 | 长期可靠性顺序：Named Tunnel > 固定 LAN/专网 IP > Quick Tunnel（URL 会变） | Quick 只适合临时场景 |
| D-12 | App 的版本与插件版本分别演进；最低支持 dsh-pocket **2.13.4** / DSH 0.3.x | 文档基于此版本；后续验证后放宽 |

## 2. 建议的仓库布局（尚未创建）

```text
apps/
  ios/
    DSHPocket.xcodeproj/                # 或 XcodeGen 的 project.yml + 生成
    DSHPocket/
      App/                              # 入口、根 NavigationStack、AppModel
      Models/                           # Host, Endpoint, CredentialRef（Codable）
      Storage/                          # DeviceStore, SecretStore(Keychain), SettingsStore
      Features/
        HostList/                       # 设备列表、空态、state badge
        AddHost/                        # 扫码、手输、确认页
        Workspace/                      # WebView 容器、设备切换条、错误页
        Settings/                       # App 锁、清理数据、关于
      Web/                              # WebSession, WebSessionPool, NavigationPolicy, AuthBridge
      Shared/                           # QR 解析、URL 规范化（纯逻辑、可单测）
      Resources/Assets.xcassets ...
    DSHPocketTests/                     # QR 解析、路由状态机、URL 校验
  harmony/
    AppScope/app.json5
    entry/src/main/
      ets/
        entryability/EntryAbility.ets
        pages/Index.ets                 # 设备列表
        pages/AddHostPage.ets
        pages/WorkspacePage.ets         # ArkWeb
        model/                          # Host, Endpoint, Store
        storage/                        # preferences + Asset
        web/                            # WebController、导航策略
        components/
      resources/base/profile/network_config.json
      module.json5
    oh-package.json5 / build-profile.json5 / hvigorfile.ts
  shared/
    protocol/qr-and-deeplink.md         # App 与文档共享的约定
    schemas/host.schema.json            # 设备元数据导入/导出用（无明文秘密）
    fixtures/qr-cases.json              # 合法/非法二维码测试数据
    review-notes.en.md                  # App Store 审核备注模板（见 §13）
```

配套：`apps/README.md` 说明如何构建两端、两个工程分别用什么工具版本。**注意**：`apps/harmony` 是 ArkTS 工程，不要把 `node_modules`、DevEco 的 `.hvigor/oh_modules` 等提交进仓库。`.gitignore` 需补 `apps/ios/build/`、`apps/harmony/.hvigor/`、`oh_modules/` 等。

## 3. 运行时架构

```mermaid
flowchart TB
  subgraph UI["展示层（SwiftUI / ArkUI）"]
    L[HostList 设备列表] --> W[Workspace 容器]
    L --> A[AddHost: 扫码/手输/确认]
    W --> S[DeviceSwitcher 切换面板]
    L --> ST[Settings]
  end
  subgraph Core["应用层（纯逻辑，可单测）"]
    DS[DeviceStore 元数据]
    SS[SecretStore 安全存储]
    RT[EndpointRouter 端点选择/失败切换]
    QR[LinkParser 链接解析/规范化]
    NP[NavigationPolicy 只许已配置 origin]
    MS[SessionManager 每设备会话池]
  end
  subgraph Web["Web 容器"]
    WV1[WKWebView / ArkWeb #A]
    WV2[WKWebView / ArkWeb #B]
  end
  subgraph Host["主机 dsh-pocket"]
    H["/?token=PIN → Cookie → DSH Web"]
  end
  A --> QR --> DS
  A --> SS
  W --> MS --> WV1 & WV2
  W --> S
  MS --> RT
  RT --> DS
  RT --> SS
  WV1 --> NP
  WV1 -->|HTTPS/HTTP| H
```

**核心类/职责（跨端同名概念）**

| 概念 | 职责 |
| --- | --- |
| `Host` | 本地设备 ID、名称、颜色、备注、端点数组、首选端点、最近端点 |
| `Endpoint` | 一个可达 URL（origin + port + path 前缀）；类型、启用、优先级、最近结果 |
| `Credential` | 与端点绑定的 PIN；**只以 opaque ref 的形式出现在模型中**，真值只在 Keychain/Asset |
| `DeviceStore` | Host 增删改查、排序、持久化、schema 版本迁移；JSON/SwiftData/preferences 均可 |
| `SecretStore` | save/read/delete PIN；Keychain 用 service + account 组合；鸿蒙用 Asset Store Kit |
| `LinkParser` | 解析 QR 文本/粘贴 URL → `HostDraft`（origin、port、PIN、类型建议）；拒绝危险 scheme |
| `EndpointRouter` | 排序可尝试端点、触发尝试、处理超时、记录成败；**只在 transport 错误时 failover** |
| `WebSessionPool` | 每设备一个 Web 会话；决定保留几只 WebView、何时回收；给切换 UI 提供快照/URL 恢复 |
| `NavigationPolicy` | 拦截导航：只允许当前主机端点同源；外链确认后交系统浏览器 |
| `AuthBridge` | 在 WebView 里识别登录页、是否已进入 DSH；用保存的 PIN 重新发起；向 UI 报「需要 PIN」 |
| `WorkspaceViewModel` | 当前设备、加载状态、错误类型、是否正在 failover |

## 4. 数据模型（示例）

> 具体序列化格式由两端各自实现；这里给语义模型。**`pin` 绝不写进这个 JSON。**

```jsonc
{
  "schemaVersion": 1,
  "hosts": [
    {
      "id": "8D2B7E1A-…",                 // 本地生成的 UUID；不是主机提供的
      "name": "家里的 Mac mini",
      "colorHex": "#4F6EF7",
      "note": "DSH + dsh-pocket 2.13.4",
      "createdAt": "2026-12-26T10:00:00Z",
      "lastOpenedAt": "2026-12-26T12:34:00Z",
      "preferredEndpointId": null,          // 用户「固定走这个」时为 id
      "lastSuccessfulEndpointId": "E1",
      "endpoints": [
        {
          "id": "E1",
          "label": "家里 Wi-Fi",
          "kind": "lan",                    // lan | easytier | quick | named | custom
          "baseURL": "http://192.168.1.23:3081",
          "pathPrefix": "",
          "enabled": true,
          "priority": 10,
          "credentialRef": "cred-6F3A",     // 指向 SecretStore 的 key，不是值
          "lastSuccessAt": "2026-12-26T12:34:00Z",
          "lastFailureAt": null,
          "lastFailureKind": null
        },
        {
          "id": "E2",
          "label": "公司专网",
          "kind": "easytier",
          "baseURL": "http://10.126.126.5:3081",
          "pathPrefix": "",
          "enabled": true,
          "priority": 20,
          "credentialRef": "cred-1C9B",     // 可以是另一个 PIN（LAN PIN）
          "lastSuccessAt": null
        }
      ]
    }
  ]
}
```

**URL 规范化规则（`LinkParser`）**

- 只接受 `http` / `https`（首版不支持自定义 path 前缀以外的协议）；拒绝 `javascript:`、`data:`、`file:`、`blob:` 等。
- 必须有一个非空 host；允许显式端口，缺省端口（80/443）规范化省略。
- 路径只保留 `/` 或用户提供的固定前缀；**丢弃 `#fragment`**。
- Query 只认 `token`（大小写敏感）与已知的 `dsh-layout` 等展示参数；**保存前把 `token` 从 baseURL 中移除，交给 SecretStore**；例如 `http://192.168.1.23:3081/?token=12345678` → baseURL `http://192.168.1.23:3081`，credential `12345678`。
- `token` 合法性：1–128 字符、无空白/控制字符（主机侧：随机 PIN 8 位、自定义 8–64 位字母数字、CLI ≥6）。
- 二维码不是 dsh-pocket 链接时：错误提示 + 不入库；不自动访问该 URL（不在识别前预览/下载）。
- 粘贴链接同样走这个解析器；手动添加没有 `token` 时允许保存但标「待填 PIN」。
- 建议的 **kind 推断**（仅提示，用户可改）：`https` + 公网域名 → `named`/`quick`（无法区分，标签可手动）；http + 私网/`.local`/单标签 → `lan`；10.x 且用户选「专网」→ `easytier`。**类型只是 UI 标签，不参与认证判断。**
- 可选：App 自己的配对深链（不在现有 dsh-pocket 里）——例如 `dshpocket://pair?url=<urlencoded>…`；README 记录约定，后续再做。

**凭据 key 设计**

- 推荐 key：`dshpocket.credential.<endpointUUID>`；iOS Keychain: service = bundle id，account = 该 key；鸿蒙 Asset: alias/secret 与该 key 对应。
- 删除端点 → 删除对应凭据（或最后做 GC；保留孤立项会给用户困惑）。
- 允许「复制 PIN」：用户显式点击时读取并写入剪贴板；不自动读剪贴板。
- 备份：iCloud Keychain 的同步视你的安全策略（凭据是否应该跨设备同步？建议**不同步**或由用户选择「通过 iCloud 备份」），在设置中说明。

## 5. 端点选择与失败切换（`EndpointRouter`）

**输入**：一个 Host 的 enabled endpoints、每个端点的 `lastSuccessAt` / 失败类型、用户首选。
**输出**：下一个要尝试的 endpoint。

**建议排序**（无用户首选时）：

1. `lastSuccessfulEndpointId`（最近成功的那个）
2. 用户设置的 priority 升序
3. 有最近成功记录的端点优先于没记录过的
4. 不知道网络类型时：LAN ≥ 专网 > Named > Quick（只是启发式；用户可改）

**打开一台设备的决策流程**

```text
用户点击 Host
  ├─ Session#hostId 仍存活？→ 显示它（最快，不重新导航）
  ├─ 否则：取候选端点（必含当前首选；不含 disabled）
  ├─ 对第 i 个端点：
  │    在 WebView 里 load(baseURL + 已保存 path，首连可带 ?token=PIN)
  │    等待：导航完成 / 导航失败 / 超时（建议连接超时 4–6s，再给页面加载宽限）
  │      - 成功（页面主体出现）→ 记录 lastSuccessfulEndpointId，结束
  │      - 传输错误/超时 → 记录失败，i+1；用户可随时取消
  │      - 得到 HTTP 响应但 401 / 登录页 → 停止自动切换 → 报「需要 PIN」
  │        （同一主机的另一端点可能有不同 PIN：设备详情里由用户手动选）
  └─ 所有候选失败 → 显示错误页 + 重试 + 换端点 + 网络诊断
```

- **绝不**在 failover 时向未配置的 host 发任何凭据；每个端点只能用自己的 `credentialRef`。
- **超时**不要设得太短：Cloudflare 冷启动、主机从睡眠醒来可能 >5 秒；建议首像素 6 秒、总等待 20 秒的分层判断，并显示「正在尝试 1/3：家里 Wi-Fi」。
- **手动切换端点**：设备详情/切换面板里列端点，用户点选即导航；下次打开记住。
- **探测（可选）**：进入页面前用 `URLSession`/`HttpClient` `GET baseURL/` 发无凭据探测。任何 HTTP 响应即网络可达；超时/连接拒绝不可达。这不能区分 401 等，只做「网络层提示」，不拿它做登录判断。
- **Quick Tunnel 变化**：URL 失效时显示具体解释："Quick Tunnel 的地址每次启动都会变。请在主机上打开 dsh-pocket 设置重新扫码，或改用 Named Tunnel"。不要默默反复重试旧地址。
- **EasyTier 被判定为 LAN**：仅显示标签；记得用 LAN 类型的 PIN。如果用户只存了 public PIN 导致 401，错误文案里要提示「这个端点使用局域网 PIN（不是公网 PIN）」。
- **DNS/网络切换**：监听系统网络变化（iOS `NWPathMonitor`；鸿蒙 connection 监听）仅做 UI 提示与取消计时器，不要自动循环重登。

## 6. 认证在 App 里的落地（`AuthBridge`）

**不变量**：认证决定权在主机端 dsh-pocket；App 仅按它的规则提交凭据、保存 Cookie。

1. **首连**：设备添加成功 → 进入 Workspace → 导航到 `baseURL/?token=<PIN>`（保留 path 前缀形式，需用 URLComponents 正确拼 query）。代理会种 `dsh_pocket_token` Cookie；若继续看到 DSH 的登录握手，它会自动 meta refresh，App 的 WKWebView/ArkWeb 正常跟随。
2. **Cookie 持久化**：用系统的持久 DataStore；**不要**设置 ephemeral session；不要每次开始时清 Cookie；不主动调用 clearAllCookies（除非用户点清除数据）。Cookie 30 天，但主机进程重启会立即失效。
3. **什么时候需要重新 PIN**：页面加载完成（`didFinish` / onPageEnd）后，用 JS 检查登录页特征（实际实现要对着 2.13.4 的登录页 DOM 写；文档建议用 `document.querySelector('form[action="/pocket-login"] input[name="token"]')` 是否存在）。若存在：
   - 若有保存的 PIN：最多自动用 `?token=` **重试一次**；
   - 仍失败 → 显示原生 sheet：「该主机的访问 PIN 已失效/变更，请输入 PIN」。输入后重载带 token 的 URL；
   - **不要连续自动重试**：主机对每个 IP 有 5 次/60 秒失败即锁 60 秒的限制，乱重试只会更久进不去。UI 应对 429/锁定文案友好提示。
   - 错误分类：主机返回登录页并不告诉你是「PIN 错」还是「过期」；统一展示「PIN 不正确或已过期」。只有 429 才提示稍后再试。
4. **登录页由谁渲染**：P0 直接让 WebView 载入 dsh-pocket 的 HTML 登录页（它自带品牌说明），统一承担所有情形（手工输入、忘记 PIN 等）。原生 PIN sheet 可 P1 再做，把输入的 PIN 存进 Keychain 再用 `?token=` 重试。
5. **PIN 尝试的本地策略**：同一密码手动一次失败后不立即自动复用；保留错误计数与冷却提示。**不要**在后台用保存的 PIN 定时试登录。
6. **退出登录**：App 里没有「dsh-pocket 登出」接口；清 Cookie 即可（`WKWebsiteDataStore` / ArkWeb cookie manager）。清除后会回到 PIN 登录页。给用户明确「清除该设备登录状态」按钮。
7. **不显示 PIN 给旁观者**：PIN 放在设备编辑页的「凭据」字段（安全输入控件）中，需要时再显示；列表不显示 PIN，二维码截图不保存到相册。
8. **认证失败与端点 failover** 的区分（见 §5）：401/登录页不是 transport 失败。

**是否需要 App 级登录？** 可选（Face ID/指纹/设备密码锁）。它只保护「本地查看凭据和打开 App」，并不替代主机 PIN。默认建议**开启要求**（尤其当设备簿里有 PIN 时）并在设置中可关闭。

## 7. 多设备切换与 WebView 生命周期（`WebSessionPool`）

**目标**：切换顺滑且不反复登录；一次加载会话、跨主机互不干扰。

- 每台「已打开过」的设备对应一个 `WebSession` 对象：`webView`（或空）、`lastURL`、`title`、`isLoading`、`lastError`、`snapshot`（可选）。
- **P0 推荐**：
  - iOS：维护最多 **2–3 个**热 WebView（按最近使用 LRU）；超出时 `takeSnapshot` 保存截图 → 销毁；切回时先显示快照，重建 WebView 并加载 `lastURL`。由于 DSH 的会话都在主机上，重建不会丢任务，只是 DOM/草稿需要重新等页面恢复。
  - HarmonyOS：P0 可先只保留**一个**活跃 Web 组件，切换时新 `Web` 载入 `lastURL`；若真机验证多 Web 组件内存可控，再做池化。**两端都必须保住 Cookie 和 `lastURL`**，会话数据在主机。
  - `lastURL` 只保存 DSH 页面路径（含会话 id），**不保存临时 token/query 认证参数**；切回时若需要登录由 AuthBridge 处理。
- **Chrome 布局**：Workspace 页顶部放 App 自己的一条很薄的导航条（返回设备列表 / 当前设备名 ▾ / 刷新 / 更多），其下是全屏 WebView。这条 bar 用原生实现，**确保任何时候都能回到家/切换**（DSH 自己的移动头部在页面内，可能被错误页覆盖）。
- **设备切换器**：底部或顶部 sheet，列出所有 Host + 当前状态 + 最近访问；点一个就切。切换动作不应该要求先退回根列表。
- **返回**：若 WebView 可以后退（`canGoBack`），先执行 WebView 后退；否则回设备列表。iOS 的 `WKWebView.allowsBackForwardNavigationGestures` 打开。注意 DSH 是 SPA，WebView 的 canGoBack 可能不可靠，要有 UI 的返回按钮兜底。
- **大型状态不持久化**：scroll 位置/未发送草稿属于 best-effort。不要承诺重启 App 后还保留草稿；DSH 自己的草稿如果存在服务器/本地存储中，WebView 的 local storage 也可能保留（取决于是否清数据）。
- **内存告警**：收到系统内存警告时优先回收非当前 WebView 的快照/实例；当前设备绝对不能因内存告警崩掉（iOS 会杀 WebContent 进程──实现上要处理 `webViewWebContentProcessDidTerminate` 并 reload lastURL）。
- **App 从后台回来**：不重载当前页面；验证 WebSocket 是否还活着（DSH 的 WS 可能已断开会重连）。若 30 秒无响应，用户可手点刷新。不要为了「刷新」每次都重新 `loadRequest` 导致丢前台状态。

## 8. 导航限制（`NavigationPolicy`）

- 构造 WebView 时就只加载**用户已添加的端点**的 origin；拦截 `decidePolicyForNavigationAction`（iOS）/`onLoadIntercept`（ArkWeb）：
  - `http(s)` 且 origin 在该 Host 的端点集合（含 path 前缀）内 → allow；
  - 同 origin 的 OAuth 类跳转（如果有）→ 允许；
  - `about:blank`、部分 `blob:` 下载 → allow（具体白名单依实测）；
  - 其他 http(s) → 显示确认：「将要打开 <host>，这是你添加的设备吗？」→ 系统浏览器打开（App 不加载）；
  - `javascript:` 只允许 App 自己 `evaluateJavaScript`，不来自页面链接；
  - `data:`、`file:` 等 → block（除非文件下载流程需要）。
- DSH 升级后若加了外部助手域名或统计脚本，策略可能误杀；应允许同源资源（iframe/script CSS）和**导航**区别对待：策略主要限制顶级导航，不阻止同源页面加载第三方资源（否则 DSH 可能不能用）。但可选：全局内容阻断器 blocking third-party analytics? No, avoid.
- 发生 403/错误页面时，确保 App 顶部 bar 仍然可用。

## 9. 「下发任务」的架构（P1，需要 spike）

**P0（已经可以做）**：`WebView` → DSH 对话页 → DSH 自带的 composer（`contenteditable`）→ 发送 → 回复。App 不拦截、不注入，只要保证文件选择等可用。

**P1 目标**：在设备列表或切换面板里直接「给某设备发任务」：弹原生 sheet，输入任务文本，选设备（+ 可选工作区/会话），提交后进入该设备的 DSH 对话页，文本已填入或已发送。

**推荐方案：`draft handoff`**

```mermaid
sequenceDiagram
  actor U as 用户
  participant App
  participant WV as WebView（目标主机）
  participant Web as DSH Web 页面（含 dsh-pocket client）
  participant RPC as dsh-pocket /dsh-pocket RPC
  U->>App: 设备列表 → 发任务 → 输入一句话
  App->>App: 本地生成 draftId；待发文本暂存内存
  App->>WV: 载入目标设备 URL（如 /?dsh-pocket-draft=<id>）
  WV->>Web: 页面加载；client 插件读取 URL 标记
  Web->>RPC: 请求取回 draft（同源 fetch，有 DSH 认证）
  RPC-->>Web: { text, workspaceId? }
  Web->>Web: 新建会话 / 定位 composer → 填入文本（或触发发送）
  U->>Web: 检查后点击发送（或已自动发送——可配置）
```

- 新增内容只在 **dsh-pocket 的 client 插件** 与一个短的 Web RPC（`task.draft.put/get`，受已有信任边界保护）；App 不直接调用 DSH 的内部 API。具体是否可行、RPC 能否被页面 fetch 认证，是 **P1 spike #1**。
- App 侧可以用 `evaluateJavaScript` 把草稿放进 `sessionStorage`：`window.name` / `sessionStorage` 在 WebView 的页面跳转间可能保留，但**不是必需依赖**；更靠谱的是 RPC 或 URL 长度受限的 query。不要指望让 URL 带长篇文本。
- 若 DSH 有官方的「打开新会话并预填」入口，优先使用官方入口（需验证 0.3.0-rc.5 是否存在）。
- 备用方案：进入空闲对话页面，由 App 用 JS 找到 `[data-composer-input]`（移动适配源码里有这个属性），聚焦后粘贴文本。**易碎**，必须标成 best-effort；绝不静默发送未确认的内容。
- 自动发送需谨慎：用户按下「发送」的确认语义不能丢；建议 P1 只填草稿，由用户在同一个 WebView 里点发送；要「一步发送」就作为明确选项。

**P2 通知**：需要 host 监听 DSH 的完成事件（插件目前没有这样的钩子）→ 手机推送服务。这涉及新的 host 端代码和 APNs / 华为 Push Kit 接入；不要放到首版范围。

## 10. 关键用户流程（iOS 与鸿蒙共用）

```text
首启: 引导页 → 空设备列表 → 「＋」
添加: 扫一扫（相机） 或 手动粘贴 URL
  → 解析结果确认页：
      设备名称 [家里的 Mac]
      地址     http://192.168.1.23:3081   (标签: 局域网)
      访问 PIN  ••••••••  [已从链接读取]
      □ 同时设为默认端点
      [测试并保存] [仅保存]
  → 保存至 DeviceStore + SecretStore → 进入 Workspace 或回列表

Workspace:
  ┌──────────────────────────────────────┐
  │ ‹设备  "家里的 Mac" ▾         ⟳  ⋯   │ ← 原生顶部条（始终可用）
  ├──────────────────────────────────────┤
  │                                      │
  │      WKWebView / ArkWeb 里的 DSH      │
  │      （对话/终端/文件/审批…）         │
  │                                      │
  ├──────────────────────────────────────┤
  │ [ 设备 A ] [ 设备 B ] [ 设备 C ] [＋] │ ← 可选底部快速切换（P1）
  └──────────────────────────────────────┘

Internet 不可达时的 Loading 覆盖层：
  正在连接「家里的 Mac」
  尝试 1/2 · 家里 Wi-Fi …（超时 6s 后）
  无法连接这个地址。可能原因：手机不在同一个 Wi-Fi / EasyTier 未连接 ...
  [重试] [改用「公司专网」] [复制诊断信息]
```

**状态定义（Workspace）**：`idle` → `connecting(endpoint, attempt i/n)` → `loadingPage` → `ready` | `needsPIN` | `unreachable` | `serverError` | `blocked`。每个状态必须能回到「设备列表」和「换端点」。

**错误分类与文案**（关键：说人话，不泄露地址中的 token）：

| 现象 | 提示与操作 |
| --- | --- |
| 超时/连接拒绝 | 可能不在同网/专网没连/隧道没开；提供重试、换端点、打开系统 Wi-Fi 设置（鸿蒙对应） |
| 证书无效 | 证书错误，可能是网络中间人；提供「返回」。不提供「永久忽略」 |
| 看到登录页/PIN 页 | 「需要访问 PIN」→ 输入或使用保存的 PIN 重试一次；失败给出限速提示 |
| 429 / locked | 「尝试太多次，请在约 N 分钟后重试」（按主机返回文案，不自行猜时长） |
| 502 | 主机的 DSH 没运行或被占用 →「请确认主机上 DSH 正在运行」 |
| Quick Tunnel URL 失效 | 解释 URL 频繁更换并引导重新扫码或改用 Named |
| 主机 DSH 被重启 | 自动重新握手或 PIN 提示（见 §6） |

## 11. iOS 实现要点（SwiftUI + WKWebView）

- 入口：`@main struct DSHPocketApp: App`；根 `NavigationStack` + `HostListScreen`。
- 数据：`@Observable final class AppModel`（或 `ObservableObject`）+ `DeviceStore`（JSON 文件 / SwiftData）。首版建议**普通 Codable JSON 文件**存 `Application Support`，配合原子写；这样 schema 迁移与单元测试都简单。
- `WKWebView` 封装在 `UIViewRepresentable` 的 `WebViewContainer` 里，由 `WebSession`（NSObject, WKNavigationDelegate, WKUIDelegate）持有。核心代理：
  - `decidePolicyFor navigationAction`：调用 `NavigationPolicy`；
  - `didFinish`：注入检测登录页的 JS；通知 `WorkspaceViewModel`；
  - `didFailProvisionalNavigation`：错误分类（NSURLErrorDomain 的 timeout、cannotFindHost、notConnectedToInternet、secureConnectionFailed…），触发 failover；
  - `webViewWebContentProcessDidTerminate`：reload lastURL，提示；
  - `runOpenPanelWith parameters` 或 via file input：iOS 14+ 的图片/文件选择（让 WKWebView 默认处理即可，必要时实现 delegate）；
  - `createWebViewWith configuration`：target=_blank 的处理（在当前 WebView 打开或拦截到系统浏览器；尽量在 App 内）。
  - `runJavaScriptConfirmPanel`、`runJavaScriptAlertPanel`：`default` 行为是**不显示**，要处理转成原生 alert，否则 DSH 的一些确认会失效。
- 网络：`NWPathMonitor` 仅做提示；不要用 `URLSession` 共享/复制 WKWebView 的 Cookie（`HTTPCookieStore` 的异步性会带来坑）。
- 扫码：`AVCaptureSession` + `AVCaptureMetadataOutput`（QR）；用 SwiftUI 包装 `UIViewControllerRepresentable`；模拟器没有相机 → 提供粘贴链接/选图片。
- 安全存储：Keychain `SecItemAdd` / `kSecClassGenericPassword`、`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`（或 WhenUnlocked；自行权衡后台访问）；**不启用 iCloud 同步**（或明确让用户选）。
- App 锁：`LocalAuthentication`（Face ID/Touch ID/passcode）；进入后台时加隐私遮罩（`scenePhase`），对 App Switcher 截图打码。
- 多任务 / iPad：支持横竖屏；`supportsMultipleScenes` 可选；键盘快捷键（`.keyboardShortcut`）P1。
- 本地化：String Catalog；至少 zh-Hans；默认开发语言可设 en（因为 App Store 元数据）；文本内容抽到资源。
- 单元测试用 `swift test` 或 XCTest：`LinkParser`、`EndpointRouter` 的逻辑不依赖 UIKit，可独立测试。
- **iOS 17+ 可用 Swift Observation**；如使用 SwiftData 需考虑迁移路径。

## 12. HarmonyOS 实现要点（ArkTS/ArkUI + ArkWeb）

- 页面：`Index.ets`（设备列表）、`AddHostPage.ets`、`WorkspacePage.ets`、`SettingsPage.ets`；通过 `router` / `Navigation` 导航。
- 数据持久：`preferences`（`dataPreferences`）存 JSON 字符串或分 key；小规模数据足够。初始化用 `AppStorage` 仅缓存运行时态。
- 安全：`@kit.AssetStoreKit`（`asset.add` / `asset.query`）存 PIN；先 `asset.add` 再持久引用 alias；不把密钥写 preferences。需要确认 API 版本是否支持目标 SDK。
- ArkWeb：`Web({ src: url, controller: this.controller })`；配置 `javaScriptAccess(true)`、`domStorageAccess(true)`；`.onPageBegin/.onPageEnd/.onErrorReceive/.onHttpErrorReceive`；`onShowFileSelector`/`onShowFileSelector` 处理 `<input type=file>`；`WebviewController` 方法上 `runJavaScript`、`backward()`、`accessBackward()`；Cookie 使用 `webview.WebCookieManager`。
  - 注意 ArkWeb 的 JS 注入由 `javaScriptAccess` 等控制；`onPageEnd` 后 `runJavaScript` 才可靠。
  - 拦截导航：`onLoadIntercept((event) => …)` 返回 true 表示拦截（按 API 文档）；做 origin 校验。
- 网络：URL 明文 cleartext 需 `network_config.json`（见 03）。可选 `connection` API 监听网络状态。
- 扫码：`@kit.ScanKit`（`scanBarcode.startScanForResult` / `scanBarcode.scanBarcode`）或系统相机/图片；需 `CAMERA` 权限与相关 metadata；先做权限声明和运行时申请。
- 真机返回：`onBackPress` 中优先 `controller.backward()`，返回 true 表示消费返回事件；在根页返回 false 退出。
- 状态管理：`@Observed` model + `@ObjectLink` 或简单 `@State`；首版不要引入过重框架。
- 测试：DevEco `ohosTest`（Hypium）单元测试 `LinkParser`/路由逻辑；真机/模拟器手动验证网络路径。

## 13. 审核备注模板（英文）

> 放到 App Store Connect「App Review Information → Notes」。需要按真实情况填写；以下为占位文本，**不要把真实 PIN 提交到公共仓库**。

```text
Hello Reviewer,

DSH Pocket is a companion client for DeepSeek Harness (DSH) — a developer
tool that the user runs on their own computer. The app does not host any
AI model or server itself. It connects only to a DSH instance that the user
has installed and configured on a personal computer that they own.

Before reviewing, please use the demo host below:

  URL:  https://<demo-host>
  Access PIN: <temporary-pin>

How to use:
1. Tap "+" on the Devices screen and choose "Paste Link"; paste the demo URL,
   then enter the Access PIN above. (The same page also supports scanning the
   QR code shown in the host's dsh-pocket settings page.)
2. The app opens the DSH web interface served from the demo host. This web
   interface is an application (not a website being repackaged): it lets the
   user run and continue coding sessions on their own DSH host, view files,
   approve actions, etc.
3. Choose a conversation (or create a new one) and type a task. You can switch
   between saved hosts at any time via the device switcher in the top bar.

The app's native functionality includes: saved device book (multiple hosts),
multiple network endpoints per host, QR pairing, encrypted credential storage,
automatic endpoint failover, an optional app lock, and a limit on navigating
to anything other than the configured hosts. The in-app web view is required
because the DSH user interface is rendered by the user's own host.

This app is not a generic remote desktop or cloud streaming service:
- The host is a personal computer owned by the user.
- All software and data run on that host; the app only displays and controls
  the host's own UI.
- Account creation and management happen on the host, not in the app.

The demo host is reachable over the internet via Cloudflare Tunnel so that
you can access it from your location. It is the same self-hosted DSH host
described above.

Thank you.
```

> 关于 4.2.7 的注意：上面如实写「通过 Cloudflare Tunnel 让审核员从公网访问」，不要隐瞒已支持公网；条款的 (a) 提到 local and LAN-based network，是否适用取决于 Apple 对具体 App 的判断。你还可以准备一个「LAN 模式下使用」的演示视频（手机与电脑在同一 Wi-Fi）供审核员参考，并在 Notes 里说明普通使用场景是同网或专网。
> 另外，App Store Connect 中的「隐私政策 URL」「支持 URL」必须真实可访问；App 内如果可注册账号则还需要账号删除入口（本项目没有账号）。

## 14. 测试策略

| 层 | 内容 |
| --- | --- |
| 纯逻辑单测 | LinkParser 的合法/非法/边界样例；URL 规范化；EndpointRouter 的排序、failover 与「认证失败不切换」；数据迁移 |
| 组件测试 | Keychain/Asset 存取、删除；DeviceStore 原子写；NavigationPolicy 的 allow/block 列表 |
| 集成（模拟器） | 加载本地假页面模拟 `form[action="/pocket-login"]`、403、502；切换设备；无需真实主机 |
| 真机矩阵 | iPhone（Face ID/无 Face ID）、iPad；HarmonyOS 手机；Wi-Fi 同网、EasyTier 专网、4G/5G + Cloudflare Named、Quick |
| 回归场景 | [02 §6](02-feature-inventory-and-requirements.md#6-验收场景建议写进测试计划) 的 9 条验收 |
| 兼容 | DSH 0.3.0-rc.5 + dsh-pocket 2.13.4 为基线；后续插件升级后跑一遍；不支持的旧版要显示明确错误 |

测试数据建议放 `apps/shared/fixtures/`，两端共用同一份 JSON，以免各自解析规则漂移。

## 15. 里程碑（建议）

| 里程碑 | 范围 | 完成标准 |
| --- | --- | --- |
| M0 文档与仓库 | 本组文档、上游同步工作流 | 已提交并 push 到 fork |
| M1 技术验证 | 手工最简 WebView 打开实际主机（LAN） | iPhone 真机能看到 DSH、登录、流式回复；鸿蒙模拟器/真机同理 |
| M2 iOS 壳 MVP | 设备簿、扫码、Keychain、切换、端点、错误态、App 锁（可选） | [02 §6] 1–5 条在 iPhone 上通过；TestFlight 内测 |
| M3 HarmonyOS 壳 MVP | 同 M2 能力 | 与 iOS 验收对等（鸿蒙真机） |
| M4 iPad + 打磨 | iPad 布局、键盘、可达性切换、审计 | 分屏 + 键盘通过；设计走查 |
| M5 快捷发任务（P1） | draft handoff spike + 小插件扩展 | 从设备列表发一句话后可在目标主机看到（若技术不可行，记录原因并保持 P0 方案） |
| M6 上架准备 | 审核 demo、隐私政策、App Store / AGC 材料 | 首次提审；TestFlight / 邀请测试 |

**风险提前量**：M1 必须先做，不要在 M1 之前投入 M2 的完整 UI——WKWebView 的 Cookie/本地网络权限/CSP 等问题会决定方案是否成立。

## 16. 需要改 dsh-pocket 的地方（尽量少，可选）

- **P0：无。** 现有 `/?token=PIN`、登录页、Cookie、移动适配、设置页全部可以直接用。
- **P1 可选**：
  - `hostId`（稳定设备标识）：在设置页/二维码里加一个字段，App 用它合并「同一主机不同端点」；不做的话 App 用本地 UUID + 用户手动归并即可。
  - `task.draft` / 页面草稿填充入口（见 §9）。
  - 一个无需认证的 `GET /dsh-pocket-info` 之类小接口（暴露版本/主机名）用于设备识别与版本检查；可以做，但非必需。
- **不要做**：为 App 开免认证接口、改公网/局域网分类默认值、移除 PIN、每次请求关闭限速。
- 如果向上游提交改动，按上游 PR 风格：主闹改动在 fork 的 apps/ 里，不经过上游；需要进上游的社区可能有价值的功能单独做 PR。

## 17. 待决问题

见 [06 决策记录与待验证项](06-risks-decisions-open-questions.md)。实现前优先做 §15 的 M1 spike。
