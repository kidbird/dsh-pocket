# 05 · 上游同步方案（fork ↔ shaobeichen/dsh-pocket）

> 适用 fork：<https://github.com/kidbird/dsh-pocket>　上游：<https://github.com/shaobeichen/dsh-pocket>。
> 基线（2026-12-26 核查）：两边 `main` 都在 `b383710`（tag `v2.13.4`），即刚 fork 时是同步的。

## 1. 当前状态与 remote 约定

```text
origin    https://github.com/kidbird/dsh-pocket.git   ← 你的 fork，可写
upstream  https://github.com/shaobeichen/dsh-pocket.git   ← 上游，只读
main      本地 main，tracking origin/main
```

本地仓库在 `/Volumes/kidbird/code/dsh-pocket`，`upstream` remote 已加好。检查偏差（左右计数：左 = 上游独有提交，右 = fork 独有提交）：

```bash
git fetch origin --prune && git fetch upstream --prune
git rev-list --left-right --count upstream/main...origin/main
# 0   0   → 完全同步
# 0   3   → fork 领先 3 个提交（比如我们的文档提交）
# 2   3   → 两边都动了，需要合并
```

没加过 upstream 的机器：

```bash
git remote add upstream https://github.com/shaobeichen/dsh-pocket.git
```

## 2. 同步模型：`main` 是 fork 的集成分支，不是上游镜像

被否决的几种做法与原因：

| 方案 | 问题 |
| --- | --- |
| 每次把 `main` 强制同步成 `upstream/main` | 会把 `docs/app` 等 fork 内容冲掉 |
| 在 fork 里 rebase 上游 | 改写已发布历史，强制推送才生效，别人（包括 GitHub 的 fork 系）跟进困难 |
| 另起一个 `app` 分支放 App，`main` 永远跟上游 | 仓库首页默认看到的是上游 README，用户找不到 App 文档；PR/默认分支都绕一圈；不采纳 |
| **`git merge upstream/main` 到 `main`（采纳）** | 上游提交原样保留、fork 提交线性叠加；冲突可控；历史可追溯 |

**规则**

1. 只**合并**（merge，可 fast-forward 时自动 FF），不 rebase、不 force-push `main`。
2. **上游拥有的文件不要改**：`lib/`、`client/`、`test/`、`scripts/`、`package.json`、`package-lock.json`、`README.md` / `README.en.md` / `README.ja.md`、`docs/` 下除 `docs/app/` 之外的文件、`.github/workflows/test.yml` 和 `release.yml` 等。要改就先给上游提 PR；上游合并后再同步回来。
3. **fork 拥有的文件**（同步时保留我们的版本）：
   - `docs/app/**` — 本次分析文档
   - `apps/**` — 未来的 iOS / HarmonyOS App 源码（目前只有定义，尚未创建）
   - `.github/workflows/sync-upstream.yml` — 自动同步工作流
   - `README.md` 中指向 App 文档的**一行**入口链接（fork-only；上游若改同一段，**合并冲突时记得只保留这一行**）
4. 其他改动（例如为了让 App 能发任务而改插件）如果最终进了 `lib/`/`client/`，要么上游接受，要么明确记录为 fork 的长期补丁并写进本节清单；目前**没有**。
5. 合并提交信息统一：`chore: sync upstream main`。不要把上游原文的 commit 改坏（merge 会保留所有 upstream commit）。

**合并前检查 diff 的范围**（应该只见 fork-owned 路径 + 上游提交带来的变化）：

```bash
git fetch upstream
git log --oneline --graph --decorate HEAD..upstream/main
git diff --stat upstream/main..HEAD
```

## 3. 自动同步工作流

文件：[`.github/workflows/sync-upstream.yml`](../../.github/workflows/sync-upstream.yml)

| 项 | 设计 |
| --- | --- |
| 触发 | 每天 UTC 03:17（北京时间 11:17）`schedule` + 手动 `workflow_dispatch` |
| 权限 | `contents: write`（用仓库的 `GITHUB_TOKEN`，无需 PAT） |
| 并发 | `concurrency: sync-upstream-main`，`cancel-in-progress: false`（两个同步不能同时跑） |
| 步骤 | 检出 fork `main`（`fetch-depth: 0`）→ 配置 bot 身份 → 加 upstream remote → `git fetch upstream main` → 若已是祖先就退出 → 否则 `git merge --no-edit` → `git push origin HEAD:main` |
| 冲突 | merge 失败 → 步骤退出 → 不 push、工作流标红，GitHub 发通知；人工按 §5 处理 |
| 成功 | 产生 merge commit 并 fast-forward 推送到 `origin/main`；受保护分支若拦截则失败，需人工或改规则 |

**为什么是直接 push 而不是自动开 PR**：这是个人 fork，上游是只读依赖，直接合并成 merge commit 最简单；出问题时 `git merge --abort` 不推送。若以后想人工 review 每次同步，把 workflow 改成用 `gh pr create` + 分支保护即可（当前没有做）。

**已知的 GitHub 行为（必须知道）**

- Fork 的 Actions 默认是关闭的。首次要：仓库 **Actions** 标签页 → 按提示 **Enable workflows / I understand my workflows, go ahead and enable them**。
- **由 `GITHUB_TOKEN` 推送产生的 push 事件不会触发其它 workflow**（GitHub 防止递归）。所以自动同步后 `Test`（`.github/workflows/test.yml`，只监听 push/PR）**不会自动跑**。我们没有为了这个去改上游的 `test.yml`，而是：重要同步后本地跑一次测试（§5）；如果想自动验证，后续可在 fork 里加一个独立的验证 workflow。
- 公开仓库 60 天无活动后，GitHub 会自动停用定时 workflow。回来时去 Actions 页面重新启用，或至少点一次 `workflow_dispatch`（手动触发）。
- 若 fork 的 **Settings → Actions → General → Workflow permissions** 被设为 "Read repository contents and packages permissions"，`GITHUB_TOKEN` 没有写权限：要改成 **Read and write permissions**（或直接用下面的 PAT 兜底）。
- 对 workflow 文件的推送在某些仓库权限下会被拒（`refusing to allow ... without workflows permission`）：见 §5 兜底。

## 4. 启用状态与首次配置

**本仓库现状（2026-12-26 已验证）**：fork 的 Actions 已启用；`Sync upstream`、`Test`、`Release` 三个 workflow 状态均为 active。
推文档后 `Test` workflow 自动跑过并成功（26s）；手动 dispatch 了 `Sync upstream`（run `51913607171`）也成功——当时 fork 与上游一致，日志显示 "Fork main already contains upstream main. Nothing to do."、push 为 `Everything up-to-date`。下一次 cron 起自动检查。

换新 fork 或重置 settings 后要做的：

1. 确认文档提交已推到 fork 的 `main`（含 `.github/workflows/sync-upstream.yml`）。
2. **Actions** 标签页 → 启用 workflows（若提示；fork 默认可能关闭）。
3. 关于写权限：本仓库的默认 `GITHUB_TOKEN` 权限是 **read**，workflow 文件里已显式声明 `permissions: contents: write`（workflow 级授权）。**第一次真正有上游改动要推送时**看一下是否 403；若被拒，再到 **Settings → Actions → General → Workflow permissions → Read and write permissions** → Save。不想全局放开就只保留 workflow 级声明。
4. **Actions → Sync upstream → Run workflow → main** 手动跑一次（本仓库已跑过）。日志会看到 merge / push 结果。
5. 以后无需登录；要改时间改 cron 即可。
6. （可选）给 fork 设置 branch protection 时**不要**开启 "Require a pull request before merging" 针对 `main`，否则自动同步会被挡住；如果确实要保护，需要把 GitHub Actions 加进允许绕过名单或改用 PR 模式。
7. **PAT 兜底**：若 `GITHUB_TOKEN` 推送失败（权限策略或 workflow 文件权限）：
   - 在 GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens，限定 **只对 `kidbird/dsh-pocket`**；
   - Repository permissions：Contents = Read and write；Workflows = Read and write（如果上游会改 workflow 文件）；Metadata = Read。
   - 把 token 存成 repo secret `SYNC_TOKEN`，workflow 的 checkout/push 用 `${{ secrets.SYNC_TOKEN }}`。
   - ⚠️ PAT 有泄露风险，优先用 `GITHUB_TOKEN`；本仓库**现在没有**配置 PAT。

## 5. 手动同步 / 冲突处理 / 回滚

**日常手动同步**

```bash
git checkout main
git pull --ff-only origin main
git fetch upstream --prune
git log --oneline --graph HEAD..upstream/main        # 先看要合什么
git merge upstream/main --no-edit                    # 有冲突见下
git diff --stat upstream/main..HEAD                   # 应该只多出 fork 自有路径
npm ci && PATH=/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin npm test   # 见下方测试说明
git push origin main
```

> **测试说明（本机 2026-12-26 实测）**：默认 PATH 下 300+ 测试中有 1 个 `download.test` 失败，因为本机 `/opt/homebrew/bin/cloudflared` 先被解析了；把 `/opt/homebrew/bin` 从 PATH 移除后 **301 个测试全过**。这是环境导致，不是代码坏。CI 的 ubuntu runner 一般没有这个预装，可直接 `npm test`。命令里的 PATH 只是示例，保留你的 node 路径（`which node`）。
> 上游的 Test workflow 使用 Node 22；本机 Node 24 也可跑（301 通过）。

**冲突处理（最常见）**

```bash
git status                 # 看哪些文件冲突
# 上游拥有的文件冲突：取上游版本（放弃本地对该文件的改动）
git checkout --theirs -- lib/xxx client/xxx package.json ...
git add <files>
# fork 拥有的文件冲突：保留本地（比如 docs/app）
git checkout --ours -- docs/app/README.md
git add docs/app/README.md
```

- **README.md 冲突**：先取上游版本 `git checkout --theirs -- README.md`，然后手动把我们那行 App 文档入口加回去（在开头的语言切换那一行后面即可），再 `git add README.md`。我们的改动只有这一行。
- 逐文件解决后：`git add -A && git commit --no-edit`（或先测完再 `git commit`）。不想现在解决：`git merge --abort`，回到同步前，下次再来。
- **绝不要**用 `git push --force` 处理冲突。
- 如果你判断合并结果不对：`git revert -m 1 <merge-commit-sha>` 可以撤销这次同步（下一次 merge 会再带入内容）。

**自动 workflow 冲突了怎么办**

- 工作流失败、没有推送，仓库状态没变（merge 只发生在 runner 上）。
- 本地按上面步骤合并、解决、测试、推送。
- 如果你在本地已经推送了修复，下次定时跑会正常 `is-ancestor` 直接跳过。

**如果 fork 远远落后上游且冲突很多**：先把本 fork 的 fork-owned 文件（`docs/app`、`apps`、`.github/workflows/sync-upstream.yml`、README 那一行）列出来备份成 patch；把 `main` 暂时 reset 到 `upstream/main`（需你明确决定；这会丢 fork 提交，等于是方案 1，不默认推荐）；再 apply patch。这是最后手段，不是常规流程（常规都用 merge）。

## 6. 同步节奏 checklist

- **自动**：每天一次，冲突/测试问题人工处理。
- **重要节点前手动跑一次**（准备 App 发版、插件升级验证）。
- 同步后：
  - [ ] `git rev-list --left-right --count upstream/main...origin/main` 的左侧为 0（没有落后）
  - [ ] `git diff --stat upstream/main..HEAD` 只有 `docs/app` 等 fork-owned 文件
  - [ ] 看了上游 changelog / 破坏性变化（尤其 `lib/proxy.mjs` 的 Cookie、认证流程、登录页 DOM、`/?token=` 行为、`/dsh-pocket` RPC）
  - [ ] `npm ci && npm test`（基线 301 pass）
  - [ ] 文档里引用的行号/行为如果变了，更新 `docs/app/01`、`02`
- 记住：上游发版是 GitHub Actions 手动 `Release` workflow（`npm run release` 用 semantic-release）。我们的同步**不会**碰 `NPM_TOKEN`，不要在上游发布流程上动手脚。

## 7. 附：也可用 GitHub 网页的「Sync fork」

- fork 页面 → **Sync fork** → Update branch。一般情况会 `merge upstream/main` 进 fork 的 `main`，与上述模型一致；有冲突时 GitHub 会提示用 PR 解决。
- 但网页按钮**不会**创建同步的 merge commit 消息、也不做测试；并且若 GitHub 判定可 fast-forward，可能只 FF 到 upstream，这也不会丢我们的提交（只有 **Discard commits** 才是危险的，不要点）。
- 自动 workflow 是它的补充，不是替代：网页按钮给只想点时使用，workflow 给「忘了去点」时保底。

## 8. 参考

- GitHub docs: [Syncing a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)、[GITHUB_TOKEN 不会触发新 workflow](https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication#using-the-github_token-in-a-workflow)、[禁用定时 workflow](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/disabling-and-enabling-a-workflow)、[Workflow permissions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)。
- 上游仓库：[shaobeichen/dsh-pocket](https://github.com/shaobeichen/dsh-pocket)（LICENSE 是 GPL-2.0，见根目录）。
