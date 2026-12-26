# 01 · 现状与底层实现原理

> 代码快照：`main` @ `b383710`（v2.13.4）。环境：macOS / Node v24.24.0 / DSH 0.3.0-rc.5。
> 引用格式：`文件:行号` 对应上面的提交；更推荐在 GitHub 上直接点相对链接（例如 [lib/proxy.mjs:929](../../lib/proxy.mjs#L929)）。

## 0. 一句话结论

**dsh-pocket = DSH Web 前面的一层「带宿主认证、局域网/公网穿透、HTML 注入」的反向代理，加上一个运行在 DSH Web 内部的设置页插件；不是一个独立的业务 API，也不是一个原生 App。**
DSH Web 自己只监听 `127.0.0.1`（loopback）；手机原本访问不到。dsh-pocket 另开 `0.0.0.0:3081`，先做自己的 PIN 鉴权，再把请求的 `Host` / `Origin` 改写成 loopback 地址转给 DSH；DSH 因此认为请求来自本机，照常认它的浏览器会话 Cookie、REST `/api` 和 WebSocket `/api/remote.mux`。

这个设计决定了 App 开发的基本路线：

- App 打开的是**同一个 DSH Web 页面**；聊天、会话、文件、终端等 UI 全部复用。
- App 的任务是：**保存多台主机的地址与凭据、切换当前 WebView、处理登录与跳转、组织好原生体验**。
- 除快捷任务入口等少数需求外，**不需要、也不应该**在 App 里重写 DSH 的会话接口。

## 1. 进程拓扑

```mermaid
flowchart LR
  subgraph phone["手机 / 平板（同 Wi-Fi、EasyTier 或在公网上）"]
    A["浏览器 / App 内 WebView"]
  end
  subgraph host["运行 DSH 的主机"]
    P["dsh-pocket 代理<br/>0.0.0.0:3081 (可配)<br/>PIN 鉴权 · Host 重写 · HTML 注入 · WS 透传"]
    W["DSH Web<br/>127.0.0.1:3080（仅 loopback）<br/>自己的 auth cookie · /api · /api/remote.mux"]
    S["lib/service.mjs<br/>端口、LAN IP、隧道生命周期、健康自愈"]
    T["cloudflared 子进程<br/>quick / named tunnel"]
    R["/dsh-pocket Web RPC<br/>设置页调用（本机挂载）"]
  end
  E["Cloudflare 边缘<br/>*.trycloudflare.com / 自己的域名"]

  A -->|"LAN：http://192.168.x.x:3081/?token=PIN"| P
  A -->|"EasyTier：http://10.x.x.x:3081/?token=PIN"| P
  A -->|"HTTPS：https://域名"| E --> T
  T -->|"http://127.0.0.1:3081"| P
  P -->|"Host/Origin 改写为 127.0.0.1:3080"| W
  S --> P
  S --> T
  A -.->|"Web UI 里的设置页"| R --> W
```

三条访问通道的差异：

| 通道 | 谁在听 | 映射方式 | 地址示例 | TLS | 公网可访问？ |
| --- | --- | --- | --- | --- | --- |
| 局域网 LAN | dsh-pocket 代理，`0.0.0.0:3081` | 无，直接访问主机私网 IP | `http://192.168.1.23:3081/?token=…` | 无（明文 HTTP） | 否，除非路由/端口转发 |
| EasyTier 专网 | 同一个代理 | 无，手机与主机在同一虚拟网段，访问专网 IP | `http://10.126.126.5:3081/?token=…` | 无 | 仅专网内 |
| Cloudflare Quick Tunnel | cloudflared → 本地代理 | Cloudflare 分配 `*.trycloudflare.com` | `https://abc-def.trycloudflare.com/?token=…` | Cloudflare 边缘 HTTPS | 是（临时域名，重启会变） |
| Cloudflare Named Tunnel | cloudflared → 本地代理 | 需在 Cloudflare 侧配置 Public Hostname 指向 `http://127.0.0.1:3081` | `https://dsh.example.com/?token=…` | Cloudflare 边缘 HTTPS | 是（固定域名） |
| 直接访问 loopback | — | 仅主机本机 | `http://127.0.0.1:3081/` | 无 | 手机不使用此路径 |

> 重要：**dsh-pocket 不会自动修改路由器端口转发**；局域网本身只能在同网段访问。要让公网用户用自定义域名访问，Named Tunnel 的「Public Hostname → Service」配置是在 Cloudflare 控制台完成的，插件只负责用 token 拉起 cloudflared；`tunnelHostname` 在插件里只用于显示二维码。v2.13.4 的 cloudflared 调用只传 token（见 [lib/tunnel.mjs:529](../../lib/tunnel.mjs#L529)），不向 Cloudflare 下发 hostname 规则。

## 2. 源码地图（运行时 vs 构建期）

| 文件 | 角色 | 备注 |
| --- | --- | --- |
| [lib/index.js](../../lib/index.js) | Cordis 插件入口：`name`、`inject`、`apply()` | 拿 `ctx.webServer.port`、订阅 `webserver/entry-url`、创建 service、装 RPC、启动代理、卸载清理 |
| [lib/proxy.mjs](../../lib/proxy.mjs) | HTTP/WS 反向代理与鉴权（约 1500 行） | 这是整个插件最核心的文件 |
| [lib/service.mjs](../../lib/service.mjs) | 服务编排：选端口、选 LAN IP、启停代理、隧道状态机、自愈 | 不处理 HTTP |
| [lib/tunnel.mjs](../../lib/tunnel.mjs) | cloudflared 的解析/下载/启动、Quick/Named 模式、`/ready` 探活 | 约 730 行 |
| [lib/web-rpc.js](../../lib/web-rpc.js) | 设置页用 Web RPC：`/dsh-pocket` + 端点分派 | 通过 `ctx.webServer` 挂 prefix，走 DSH 的请求信任检查 |
| [lib/settings.mjs](../../lib/settings.mjs) | 设置与 token 文件读写（atomic + 0600） | `$DSH_HOME/dsh-pocket/` 下 |
| [lib/ip.mjs](../../lib/ip.mjs) | 上游 Host 的解析（`DSH_POCKET_UPSTREAM_HOST`，默认 `127.0.0.1`） | |
| [lib/restart.js](../../lib/restart.js) | 以 detached 子进程重启当前 DSH 进程 | Desktop 上禁用 |
| [bin/dsh-pocket.mjs](../../bin/dsh-pocket.mjs) | 独立 CLI：不依赖 DSH 插件 | 没有设置页、没有自愈、没有 named tunnel，见 §7 |
| [client/index.jsx](../../client/index.jsx) | 设置页 React 组件 + 轮询/更新按钮/i18n | 约 766 行 |
| [client/mobile/mobile-apply.tsx](../../client/mobile/mobile-apply.tsx) | 向 DSH Web 页注入移动适配（CSS、抽屉、导航、输入框处理等） | 约 415 行 |
| [client/build.mjs](../../client/build.mjs) | 用 esbuild 把上面的 TSX 打成 `client/client.js` | 改客户端后要 `npm run build:client` |
| [client/api.js](../../client/api.js)、[client/pocket-locales.js](../../client/pocket-locales.js) | RPC 端点/状态脱敏辅助；zh/en/ja 文案 | |
| [cordis.patch.yml](../../cordis.patch.yml) | DSH bundle 声明：装 `dsh-pocket` 后自动插入插件 | |
| [package.json](../../package.json) | `dsh.bundle.patch`、`dsh.client.inject`、`files` 等 | npm 包只发布 `bin/lib/client/...`，**不发布** `docs/` |

## 3. 启动与加载流程

1. DSH 加载 profile 的插件（bundle `cordis.patch.yml` 插入 `dsh-pocket`）。
2. `lib/index.js: apply(ctx, config)` 执行：读取 `ctx.webServer.port`（DSH 真正监听的 loopback 端口）。尝试判断是否桌面端和是否 advanced 模式。
3. 建立 `createLaunchTokenResolver()`：订阅 `webserver/entry-url` 事件，拿到 DSH Web 的入口 URL 里的 `?token=`（DSH 的浏览器启动 token，不是访问 PIN）。事件参数必须 `{ global: true }`，因为其 subject 是 WebServer；拿不到缓存时会主动 `ctx.emit(ctx.webServer, 'webserver/entry-url', base, entries)` 一次（5 秒节流），旧版 DSH 回退 `ctx.connection.authenticatedUrl()`。
4. `createPocketService({...})`：`dshPort` = 上面拿到的 port；代理端口 = `proxyPort()` 设置值（默认 3081）。传入回调：`getLanEnabled`、`getLanIpOverride`、`auth`、`launchToken`、`getTunnelConfig`、`onTunnelReady` 等。
5. `installPocketRpc(ctx, {...})` 注册设置页 RPC。
6. **自动启动代理**（不等待用户点开关）：`service.startProxy()` → 从配置端口起最多试 10 个端口；随后 `service.restoreTunnelIfNeeded()`，用 `tunnel-auto.json` 恢复上次开启过且是自动模式的隧道。
7. 卸载时：先撤 RPC 监听和入口 URL 订阅，再 `service.dispose()`（停代理、停 cloudflared、清 timer；有 a disposed 栅栏，防止异步启动晚到产生泄漏）。

设计要点：**「装好就能用」**——局域网访问代理默认启动，不需要额外启一个服务。只有公网隧道需要用户显式打开（并勾选免责声明）。

## 4. 访问控制（Host 策略与 PIN）

### 4.1 Host 分类

`classifyHost()`（[lib/proxy.mjs:329](../../lib/proxy.mjs#L329)）只看 Host 字符串：

| 类别 | 匹配（概括） | 默认认证 |
| --- | --- | --- |
| `loopback` | `localhost`、`127.*`、`::1`、`0.0.0.0` | 由 `lanAuthEnabled` 决定；未开启 LAN 认证时免 PIN |
| `lan` | RFC1918 私网（10/8、172.16/12、192.168/16）、CGNAT 100.64/10、IPv6 ULA / link-local、`.local`、单标签主机名 | 由 `lanAuthEnabled` 决定（默认 true → 要 PIN） |
| `public` | 其他（含公网 IPv6、公网域名、空 Host） | **始终需要公网 PIN**（fail closed） |

`classifySource()` 看 TCP 源地址。`policyHost()`（[lib/proxy.mjs:390](../../lib/proxy.mjs#L390)）取两者中**更严格**的结果：例如 Cloudflare 回连时源地址是 `127.0.0.1`，但 Host 是公网域名 → 仍按 public 处理，不会因回连是本机就被当成免 PIN 的 loopback。反过来，远程的人伪造 `Host: 127.0.0.1` 也没用，因为源地址会让它按 LAN/public 处理。这是 issue #90 的防绕过修复。

### 4.2 两个 PIN、两个开关

- **公网 PIN**：文件 `$DSH_HOME/dsh-pocket/token`，默认 8 位数字，由 `crypto.randomInt` / CSPRNG 生成。Quick Tunnel **每次就绪时自动轮换**（若用户没有自定义 PIN）；Named Tunnel 不轮换（自定义 PIN 或长生命周期隧道用）。
- **LAN PIN**：文件 `$DSH_HOME/dsh-pocket/token-lan`，同样 8 位数字随机生成；可以在设置页刷新（会让旧 LAN 凭据立即失效）。
- `lanAuthEnabled`（默认 true）：控制非公网 Host 是否要 PIN。**关掉它等于「同网内谁都能开你的 DSH」**，所以默认不关。
- `lanEnabled`（默认 true）：LAN 总开关；为 false 时，非公网 Host 请求直接 403（而 loopback 与 public 不受影响）。
- 手动 `lanIpOverride`：把某个裸 IP 强制按 LAN 凭据处理（可填公网 IP，此时该 IP 走 LAN PIN 而不是公网 PIN）。EasyTier / Tailscale 的网段通常本来就是 RFC1918 或 100.64/10，会被自动归为 LAN，不需要特殊白名单。
- 自定义 PIN：8–64 位字母数字；`publicPinCustom` / `lanPinCustom` 一旦设置，对应的 PIN 不再自动轮换。`最小 6 位` 只适用于 CLI 的 `--pin`。

> 对 App 的直接影响：**每台主机最多有两套 PIN**（public PIN 通常随 Quick Tunnel 轮换；LAN PIN 可长期保存）。App 的设备模型必须能区分「来自公网通道的 PIN」与「来自 LAN/专网的 PIN」，并允许一个设备保存多条端点 + 各自的 PIN（详见 02 / 04）。

### 4.3 登录、Cookie 与「每进程 sessionKey」

认证检查见 `authCheck()`（[lib/proxy.mjs:509](../../lib/proxy.mjs#L509)）。两种通过方式：

1. **查询参数**：`?token=<PIN>`。首次成功时给响应种 Cookie（`maybeSeedAuthCookie`），后续请求不再需要 URL 带 PIN。
2. **Cookie**：`dsh_pocket_token=<hash>`。`hash = sha256(<PIN> + ':' + sessionKey)`（[lib/proxy.mjs:136](../../lib/proxy.mjs#L136)），`sessionKey = randomBytes(16).toString('hex')` 每个 DSH 进程随机生成、**不落盘**。`Max-Age=30 天`、`HttpOnly; SameSite=Lax; Path=/`；当请求是 HTTPS（含 `x-forwarded-proto: https`）时加 `Secure`。
   - 因此：**DSH 进程重启后，旧的 dsh-pocket cookie 立即失效**，App 需要重新走一次 PIN 登录（通常是打开登录页或用 `?token=`）；这正是「会话保持」的上限——30 天只对同一个进程有效。
   - Cookie 值不可逆推出 PIN，且因为混了 sessionKey，读 Cookie 也拿不到可重放的 PIN。
3. 未通过时：返回 200 的登录 HTML 页（含输入框，POST 到 `/pocket-login`，表单字段 `token`）；如果是 JSON/API 请求则返回 401。暴力尝试由速率限制拦截。

登录端点（[lib/proxy.mjs:995](../../lib/proxy.mjs#L995) 附近）：`POST /pocket-login`，请求体上限 1024 字节，成功后 302 到 `/?dsh-pocket-auth=1` 并 Set-Cookie；失败则重新渲染登录页。`/dsh-pocket-ios/login` 被显式返回 404（用于让「Pocket for DSH」等原生客户端回退到 `/pocket-login`，与 App 无关，但说明社区已有 iOS 客户端在用这个协议）。

**速率限制**（`DEFAULT_RATE_LIMIT`，[lib/proxy.mjs:149](../../lib/proxy.mjs#L149)）：

| 维度 | 默认 | 说明 |
| --- | --- | --- |
| 每 IP | 60 秒内 5 次失败 → 锁 60 秒 | 窗口内成功会清零该 IP 的失败计数 |
| 全局 | 50 次失败 → 锁 30 秒 | 避免分布式枚举 |
| 握手次数 | 每 IP 60 秒 3 次 | 针对 DSH launch token 注入引发的登录握手，不是 PIN 尝试 |
| 客户端 IP 的识别 | 只有当 socket 源地址是本机时才看 `cf-connecting-ip` | 不信 `x-forwarded-for`，防伪造 |

### 4.4 三种请求在代理里的决策顺序

```text
请求到达 0.0.0.0:3081
  │
  ├─ Host 归一化 / classifySource → policyHost（Host 声明与源地址取严）
  ├─ lanEnabled=false 且 policyHost=lan → 403（只有 LAN 被关）
  ├─ isProtectedHost? → 是则 authCheck：
  │      cookie 有效？通过
  │      query ?token=PIN 有效？通过并种 cookie
  │      都不行 → 登录页 / 401；同时累加限速
  ├─ 去掉 Desktop 注入标记（stripDesktopMarkers，桌面模式不注入）
  ├─ 透传 body（流式，不缓冲大文件）；过滤 hop-by-hop 头
  ├─ 改写 Host / Origin / Referer / sec-fetch-site → loopbackAuthority（127.0.0.1:dshPort）
  ├─ 根路径且无 DSH auth cookie → upstreamPathWithLaunchToken() 加 DSH launch token
  ├─ 转给 DSH；处理 303/401/403 的特殊改写（§4.5）
  ├─ 响应是 text/html → 注入脚本，修长度/缓存头
  ├─ 响应是 text/json 且可压 → gzip/br 压缩
  └─ 回给客户端
```

### 4.5 与 DSH 自己的登录 Cookie 配合（launch token 握手）

dsh-pocket 的 PIN 只保护「dsh-pocket 的门」。门后还有 DSH Web 自己的浏览器认证（`dsh-auth-*` Cookie，按 authority 绑定）。DSH 支持用 `webserver/entry-url` 事件下发的入口 URL 里的 `?token=<launchToken>` 换 DSH 自己的 Cookie。代理的做法：

1. 页面级 GET（例如 `GET /`）且请求没有可用的 DSH auth cookie：把 launch token 拼到 query 上（`upstreamPathWithLaunchToken`，[lib/proxy.mjs:743](../../lib/proxy.mjs#L743)）。
2. DSH 校验后 303 到干净 URL 并 `Set-Cookie`。**iOS Safari 对「从 IP 源发出的 3xx 响应不保存 Cookie」有历史问题**，所以代理把 303 改成 **200 + `<meta http-equiv="refresh">`** 页面；即使如此仍失败就用 3 次握手上限防死循环（超过后显示带 `?dsh-pocket-retry=1` 的说明页）。
3. 已有 DSH Cookie 时：如果 GET `/` 返回 401，代理改为 303 到 `/?dsh-pocket-auth=1` 再试一次（处理「dsh-pocket 的 Cookie 还在但 DSH 的进程内 Cookie 失效」）；成功一次就清零该 IP 的握手计数。
4. 对 `?dsh-pocket-auth=1` 的请求，若上游仍 401，会返回带自动重试的页面，避免要求用户手动刷新。

**对 App 的启示：** WebView 第一次载入 `...?token=PIN` 后，代理自己会完成 DSH 内部登录的 303→200 改写；App **不要禁用 meta refresh**，也不要自定义处理 3xx 逻辑，否则可能丢 DSH Cookie。

### 4.6 HTML 注入与其他响应处理

- 只对 `Content-Type: text/html` 且**未压缩**的响应注入。为了不受 DSH 默认压缩影响，请求 HTML 时会给上游发送 `accept-encoding: identity`，再在回程自己压（浏览器支持 br 时 brotli q6，否则 gzip；≥1KB、非 event-stream、长度已知）。注入点为 `<head...>` 之后，插入 `DEFAULT_INJECT`（一个<script>）。`DEFAULT_INJECT` 包含浏览器 polyfill（`crypto.randomUUID`、`AbortSignal.any`、`Promise.withResolvers`）和 transport shim（让脚本以为自己运行在 loopback/Electron 环境，解决明文远程访问时「非安全上下文」「非本机上下文」的功能缺失）。客户端移动适配脚本则通过 DSH 自己的 client 插件机制加载，不走这段注入。
- Desktop 的 403（DSH Desktop 有 browser access gate → text/plain 403）在代理里会被改写成一张中文说明的 HTML 页（`desktopAccessBlockedPageHtml`），不会注入移动适配。
- 上游不可达时返回 **502 + 固定中文文案**；HTML 注入失败/不匹配会被安全忽略。
- 响应会去掉 ETag / Last-Modified / Expires 等，注入后的响应加 `cache-control: no-store`。
- Header 大小写按 Node 的原始 header 数组保留重复的 set-cookie（用原始 headers 写法）。WebSocket 用 HTTP Upgrade 透传：`101` 时把 `rawHeaders` + `proxyHead` 原样写回客户端；双向 `pipe`；不缓冲。

### 4.7 WebSocket 与心跳

- 所有 WS 升级请求走同一套 Host 策略 + PIN 鉴权（`?token=` 可用于 WS，且同一限速）。
- 通过后同样改 `Host` 并保留 upgrade；接上 `attachWebSocketHeartbeat()`（[lib/proxy.mjs:882](../../lib/proxy.mjs#L882)，被动计数式）：每 30 秒检查一次，浏览器 → 上游方向 8 个周期（约 4 分钟）没有任何入站数据就认为链路死了，销毁 socket。它**不往透传 socket 上写 ping 帧**，以免和 DSH 自己的 WebSocket 协议冲突。
- 该心跳的初衷：Cloudflare 等中间层断线后，TCP 可能很久不报错，加心跳能更快释放连接。（issue #238；断线检测不是「保活」，是「发现已经死掉」。）

## 5. 隧道（Cloudflare）生命周期

### 5.1 两种模式

| 项目 | Quick Tunnel | Named Tunnel |
| --- | --- | --- |
| 用户输入 | 点一个按钮并确认免责声明 | **Cloudflare Tunnel token** + 自己的 hostname（仅显示） |
| cloudflared 参数 | `--no-autoupdate tunnel --url http://127.0.0.1:<proxyPort> --protocol http2 --metrics 127.0.0.1:<metricsPort>` | `--no-autoupdate tunnel --protocol http2 --metrics ... run`，环境变量 `TUNNEL_TOKEN` |
| 公网 URL | 从 stderr 的正则 `/https:\/\/(?!api\.)[a-z0-9-]+\.trycloudflare\.com/i` 抽取 | 读 `tunnelHostname` |
| Ready 判据 | 看到 URL + `/ready` 的 `readyConnections > 0` | stderr/stdout `Registered tunnel connection`（30 秒超时） |
| URL 变化 | 每次启动一般都会变 | 固定（由 Cloudflare Public Hostname 决定） |
| PIN | 每次 ready 自动轮换（除非自定义） | 不轮换 |
| 典型用途 | 临时从外网访问，验证一下 | 长期、域名固定访问 |

Named Tunnel 还需要**在 Cloudflare Zero Trust 里**给这条 tunnel 添一个 Public Hostname，Service 指向 `http://127.0.0.1:3081`（或 `http://localhost:3081`）；本插件并不代替你配置这一步。cloudflared 的 `--url` 只用于 quick。

### 5.2 cloudflared 的「自带」机制

- 解析顺序（[lib/tunnel.mjs:446](../../lib/tunnel.mjs#L446)）：`DSH_POCKET_CLOUDFLARED` 环境变量 → PATH 中的 `cloudflared` → `$DSH_HOME/dsh-pocket/bin/cloudflared[.exe]` 或带平台名的缓存文件 → 都没有才下载。
- 下载：从 GitHub release 的 latest 下载（多个镜像包括 ghproxy / gh.ddlc / gh-proxy；macOS 还有清华 TUNA 的 brew bottle）；支持 8 段并行（≥8MB 文件）、2MB 探测、慢速阈值回退；下载中报告 `downloading` 阶段。下载完成的二进制会 `chmod 755` 并校验大小（>1MB）；Linux 上会丢弃带 `@@HOMEBREW_PREFIX@@` 的 bottle 文件。`tar.gz` 用系统 `tar` 解包。
- 启动 cloudflared 前**移除** `HTTP_PROXY/HTTPS_PROXY/ALL_PROXY/NO_PROXY`（大小写两种）等代理环境变量——否则某些环境里会把 cloudflared 自己的流量绕进用户配置的代理，导致「隧道起来了但连不上」。
- cloudflared 子进程带 metrics HTTP 端口（由 `pickFreePort` 选空闲端口）：`probeTunnelReady({port})` 访问 `http://127.0.0.1:<metrics>/ready`，`readyConnections > 0` 即连接就绪；404 视为 `unsupported`。退出（kill）先 TERM，3 秒后仍在则 SIGKILL；退出事件会通知 service。

### 5.3 自愈与自动恢复

- 健康检查默认每 20 秒一次（`healthCheckIntervalMs`），在 30 秒启动宽限后，连续失败 3 次 → 重启隧道；退避 [5,15,30,60,120] 秒，最多 5 次；稳定 10 分钟后退避计数清零（`healthStableMs` 600000）等。阈值集中在 `service.mjs` 顶部。
- `tunnel-auto.json` 记录「用户开启的隧道模式」；DSH 重启后代理先起来，`restoreTunnelIfNeeded()` 会把上次的隧道重新拉起。
- 状态机 `tunnelState.phase`：`idle → starting → registering / downloading → ready → error`，以及 `restarting`；`tunnelHealth = { readyConnections, consecutiveFailures, restarts, lastCheckAt, lastError }`。
- 自愈只处理代理**进程内**能看到的故障。如果手机无法到达主机（网络断开），恢复由 App 做（重试 + 地址切换）。
- 管理面：设置页的「打开/关闭隧道」「更新 cloudflared」按钮、`tunnel.start` RPC 的 `disclaimer === true` 硬校验、Desktop 的 `pocket.update` / `pocket.restart` 被禁用。

### 5.4 LAN IP 选择

`selectLanIPv4(interfaces, blacklist)`（[lib/service.mjs:59](../../lib/service.mjs#L59)）会按网卡类型打分，优先「物理网卡」、扣分/排除虚拟网卡和 VPN 类（Tailscale 等）；支持 `blacklist`（网卡名或 IP）；WSL 下会调用 Windows 的 `ipconfig.exe` 解析出宿主 Windows 的局域网 IP。设置里也可以 `lanIpOverride` 手动指定。候选列表 `lanCandidates` 会在设置页以多个二维码/链接展示，方便手机在多个网卡中选对。

## 6. 提醒：EasyTier 专网属于哪种路径？

EasyTier 默认的 `10.126.126.0/24`（文档示例）与 Tailscale 的 `100.64.0.0/10` 都会被 `classifyHost` 判为 **LAN**（RFC1918 / CGNAT），走 LAN PIN。因此：

- 手机只要加入了同一个 EasyTier 网络，直接访问 `http://<专网IP>:3081/?token=<LAN PIN>` 就行；不需要隧道，不需要改代理。
- 若你的 EasyTier 配置使用公网可路由地址，或者做了端口映射，则会按 public 处理，走公网 PIN（fail closed）。
- **iPhone 上如何加入 EasyTier 网络** 与「dsh-pocket 怎么做」是两层问题：EasyTier README 只列了「Windows/macOS/Linux/FreeBSD/Android」作为平台，但提供 WireGuard Portal，让安装了 WireGuard 的 iOS/Android 设备作为客户端接入整个 EasyTier 网络（详见 03 的前置条件）。
- 本仓库代码里没有任何 EasyTier 专属代码。这一点对设计 App 很关键：**地址由用户填，App 不需要判断网络类型**；只要它能访问那个 IP/端口即可。

## 7. Web 设置页（client）与 Web RPC

**设置页**（`client/index.jsx`）是 DSH 设置界面里的一个 section。它每 3 秒 `pocket.status` 轮询一次，展示：当前代理端口、LAN URL/二维码、LAN 开关与 LAN PIN、公网隧道状态（quick/named，二维码、URL、health）、PIN（显示明文 + 复制/刷新/自定义）、高级设置（面板右边栏开关、`lanIpOverride`、端口、cloudflared 路径、blacklist 等）、「检查更新 / 更新并重启」和重启提示。另有免责声明确认（首次打开 Quick Tunnel 必须勾选）。它会把 `accessToken` 与 `lanToken` **明文**放进 status 响应（设置页要显示/做二维码），这一点是 App 认证设计要考虑的：能调用 `/dsh-pocket` 的人就能拿到 PIN，所以该 RPC 必须保持在 DSH 浏览器认证之后。

**RPC 机制**（[lib/web-rpc.js](../../lib/web-rpc.js)）：

- 挂载：`POST /dsh-pocket/<endpoint>`，JSON body，上限 8MB；优先挂到 `ctx.webServer` 的 prefix route（经 `ctx.connection.requestRejection(req)` 做 DSH 的信任检查），旧版 DSH 回退到 `ctx.connection.rpc.handle('/dsh-pocket', handler, { authority: 'loopback' })`。返回 `server-response` 信封（`result.ok / result.error`）。
- 端点：`pocket.status`、`tunnel.start`、`tunnel.stop`、`tunnel.setConfig`、`pocket.version`、`pocket.update`、`pocket.restart`、`token.lanRefresh`、`lanAuth.setEnabled`、`lan.setOverride`、`lan.setEnabled`、`mobile.rightbar.setEnabled`、`pin.setCustom`、`pocket.reset`。
- 更新：`pocket.update` 执行 `dsh plugin --profile <profile> update dsh-pocket --latest -w`，超时 180 秒；成功后自动重启。`pocket.restart` 用 detached node helper（等端口 20 秒 + SIGTERM 当前进程；等待期间每 200ms 试连一次）。桌面端这些操作被禁用（返回 `desktop-host-restart-not-supported`）。
- **这个 RPC 不是给 App 用的外部 API**；它是设置页用的同源接口。App 想用某个 RPC，只能在 DSH Web 页面上下文/已登录 Cookie 下调用。

## 8. 测试验证

在本次分析的环境（macOS arm64，Node v24.24.0）实测：

```bash
npm ci
# 默认 PATH 下：1 个失败，原因见下
npm test
# 排除 /opt/homebrew/bin 后（该目录里有用户预装的 cloudflared，会先于仓库下载逻辑被解析）
PATH="$(dirname "$(command -v node)"):/usr/bin:/bin:/usr/sbin:/sbin" npm test
```

结果：**301 个测试，301 通过，0 失败**（约 7 秒）。默认 PATH 下 `test/download.test.js` 的 1 个失败不是这次改动引入的回归：该测试期望走仓库自己的下载/缓存路径，但环境里的 Homebrew `cloudflared` 抢先命中 `resolveCloudflared`；与 issue #15 的描述一致。文档里引用「301」这个数字比 README 里旧的「109」更新。

改客户端源码后必须 `npm run build:client`（会重新生成 `client/client.js`，一个 3000 多行的 bundle，**不要手动改它**）。

## 9. 现状边界：千万不要误读成已经有的能力

| 以为「已有」 | 实际 |
| --- | --- |
| 多台设备的聚合 / 设备列表 | ❌ 没有。一个插件实例只服务自己这台 DSH。设备簿是 App 的职责。 |
| 每设备独立账号 / 权限 | ❌ 没有。只有一个（或两个：public / LAN）共享 PIN。`docs/三通道独立管理改造方案.md` 里的「设备凭据」只存在于 fork 的 `feat/per-device-credentials` 分支，**不在 main**。 |
| 用户注册/登录 | ❌ 没有账号系统。 |
| mDNS/自动发现 | ❌ 没有。靠二维码 / 手输地址。 |
| 推送通知 | ❌ 没有。dsh-pocket 只在浏览器里用 WebSocket。 |
| 对外 HTTP API 用来「下发任务」 | ❌ 没有专门接口；App 用 DSH Web 自身的输入框。DSH 内部 API 是会随版本变化的私有实现。 |
| Named tunnel 自动配置 Cloudflare DNS | ❌ 不做。插件只按 token 启 cloudflared；hostname 仅用于二维码。 |
| 公共 CA 签发 LAN 证书 | ❌ LAN 是纯 HTTP。公网经过 Cloudflare 才有 HTTPS。 |
| 手机不需网络就能访问 | ❌ 当然不行。同 LAN / 专网 / 公网隧道至少满足其一。 |

以上边界不是缺陷清单，而是 App 的边界条件：**App 要解决的是「把多台主机收拢到一个入口 + 管理凭据 + 处理网络可达性」，不是重做 DSH。**
