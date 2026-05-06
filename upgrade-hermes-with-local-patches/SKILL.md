---
name: upgrade-hermes-with-local-patches
description: 升级本地 Hermes 到新版本时，先备份、隔离 worktree 演练、按语义重放本地 patch，通过测试后再切主仓库、重启 gateway 并做主链路/投递回归验证。
version: 1.1.0
---

# Upgrade Hermes With Local Patches

> Public version: commands assume a standard Hermes checkout at `~/.hermes/hermes-agent`; adapt paths/profile names if your install differs.


用于**本地有自定义 patch** 的 Hermes 升级场景。目标不是“能拉新代码”，而是避免一升级就把 custom relay、gateway guard、cron/Weixin、doctor、依赖锁定这些保命 patch 打没。

## 什么时候用

满足任一条件就必须用：

- 用户说要升级 Hermes / `hermes update`
- `~/.hermes/hermes-agent` 有未提交改动或本地 commit
- 本地保留了 custom relay / gateway / cron / dependency lock 相关 patch
- 升级后需要确认主模型、gateway、cron 投递仍然正常

## 铁律

1. **不要裸 `hermes update` / reset / checkout / clean。**
   - 先备份，再隔离演练，再切主仓库。
2. **先在 worktree/clone 演练。**
   - 主仓库正在支撑 gateway，别拿线上实例当小白鼠。
3. **冲突按语义合，不按旧代码硬套。**
   - upstream 可能已有更好方案，保留“能力”，不是保留“旧块”。
4. **gateway 只能用 `hermes gateway restart`，不要从 gateway 子进程里 `stop; start`。**
   - `stop` 可能 `launchctl bootout` 把承载当前会话的 gateway 干掉。
5. **`hermes --version` 的 behind 提示可能有缓存或受本地 patch commit 影响。**
   - 真实判断用 `git rev-list --left-right --count HEAD...origin/main`。
6. **输出里不能泄露 key/token。**
   - 看到凭证统一写 `[REDACTED]`。

## 当前已知必须保护的本地 patch

### 1. `run_agent.py`
必须确认仍有：

- `HermesCompat`
- `_custom_endpoint_headers()`
- 对 `self.provider.startswith("custom")` 的 header 注入
- `_supports_reasoning_extra_body()` 中 `xiaomimimo.com` 白名单

作用：

- 让 `custom:aixj.vip` 这类 relay 不因默认 OpenAI SDK UA 被拦。
- 让小米官方 provider 的 `reasoning_effort` 参数能传给 API。

### 2. `agent/auxiliary_client.py`
必须确认仍有：

- `HermesCompat`
- `_custom_endpoint_headers(base_url)`
- custom endpoint 构造 `OpenAI(...)` 时带 `default_headers=...`
- 如果有 `anthropic_messages` fallback 到 OpenAI-wire，也要带 custom headers

作用：

- 防止主链路正常，但辅助链路（vision / compression / session_search / delegate 等）翻车。

### 3. `hermes_cli/doctor.py`
必须确认仍有：

- `_optional_toolsets`
- 不把 `discord / rl / homeassistant / image_gen` 这类可选工具缺 key 当顶级故障

作用：

- `hermes doctor` 少点假红。

### 4. `package.json` / `package-lock.json`
必须确认仍有：

- `basic-ftp = 5.3.0`

### 5. `hermes_cli/gateway.py`
必须确认仍有：

- gateway 子进程内拒绝 destructive launchd stop 的 hard guard
- `_is_invoked_from_gateway_child()` 或等价判断
- `write_planned_stop_marker(...)` 语义不能丢

作用：

- 防止再次从 gateway 子进程里执行 `hermes gateway stop; hermes gateway start` 把自己修挂。

### 6. cron / Weixin / contextvars 相关
重点文件：

- `cron/scheduler.py`
- `gateway/platforms/weixin.py`
- `tools/send_message_tool.py`
- `model_tools.py`
- `tools/cronjob_tools.py`

重点语义：

- `deliver=origin` 能恢复当前会话来源
- sync→async bridge 在 aiohttp 场景里运行在真正 Task 中
- contextvars 跨线程保留
- Weixin `ret=-2` / context_token retry 行为清晰
- `last_delivery_error` 能暴露投递失败

注意：`ret=-2` 可能是真限流，不要把“修了重试逻辑”说成“微信投递彻底好了”。

## 标准升级流程

### Phase 0：读 skill / 读状态

```bash
cd ~/.hermes/hermes-agent
git status --short
git branch --show-current
git rev-parse --short HEAD
git fetch origin main --prune
git rev-parse --short origin/main
git rev-list --left-right --count HEAD...origin/main
```

记录：

- 当前 branch
- 当前 HEAD
- `origin/main`
- ahead/behind
- `status --short`

如果输出太大被压缩，改用更窄命令或 Python 小输出，不能把 `1 lines output` 当证据。

### Phase 1：持久备份主仓库本地改动

```bash
cd ~/.hermes/hermes-agent
mkdir -p ~/.hermes/patch-backups
ts=$(date +%Y%m%d_%H%M%S)
patch="$HOME/.hermes/patch-backups/hermes_pre_upgrade_${ts}.patch"
meta="$HOME/.hermes/patch-backups/hermes_pre_upgrade_${ts}.meta.txt"

git diff --full-index --binary HEAD > "$patch"
{
  echo "timestamp=$ts"
  echo "repo=$PWD"
  echo "branch=$(git branch --show-current)"
  echo "head=$(git rev-parse HEAD)"
  echo "origin_main=$(git rev-parse origin/main)"
  echo "ahead_behind=$(git rev-list --left-right --count HEAD...origin/main)"
  echo "patch=$patch"
  wc -c "$patch"
  echo '--- status --short ---'
  git status --short
} > "$meta"
```

如果要切主仓库，还要建备份 branch + stash：

```bash
cd ~/.hermes/hermes-agent
ts=$(date +%Y%m%d_%H%M%S)
git branch "backup/pre-upgrade-main-${ts}" HEAD
git stash push -u -m "pre-upgrade-main-${ts}"
```

说明：

- `git stash` 是保存现场，不是丢现场。
- 不要用 `reset --hard` / `checkout -- .` / `clean`。

### Phase 2：创建隔离 worktree 演练

```bash
cd ~/.hermes/hermes-agent
wt="$HOME/.hermes/hermes-agent-upgrade-$(git rev-parse --short origin/main)"

# 只删除 git 已登记的旧 worktree；不要 rm -rf 随便删路径。
if git worktree list --porcelain | grep -Fqx "worktree $wt"; then
  git worktree remove --force "$wt"
fi
if [ -e "$wt" ]; then
  echo "PATH_EXISTS_NOT_REMOVED=$wt"
  exit 3
fi

git worktree add -b "upgrade/$(git rev-parse --short origin/main)-local-patches" "$wt" origin/main
```

### Phase 3：在 worktree 里应用本地 patch

```bash
cd "$wt"
git apply --3way ~/.hermes/patch-backups/hermes_pre_upgrade_*.patch
```

如果冲突：

1. 用 `git status --short` 看 `UU` 文件。
2. 搜 `<<<<<<<` / `>>>>>>>`。
3. 按上面的“必须保护语义”合并。
4. 合完后：

```bash
git add <resolved files>
git diff --check
git status --short
```

常见冲突合并原则：

- `agent/auxiliary_client.py`：保留 upstream 的新 provider/router 能力，同时给 OpenAI-compatible custom endpoint 补 `default_headers=_custom_endpoint_headers(...)` 和 query 参数处理。
- `model_tools.py`：既保留 contextvars 跨线程，又保留 timeout 时可取消 worker loop 的能力。
- `gateway/platforms/weixin.py`：`ret=-2/unknown error` 可作为 stale context_token 重试；真正 rate limit 要 backoff 并暴露错误。
- `run_agent.py`：custom provider headers、provider profile headers、小米 reasoning、context_length 校验都别互相覆盖。
- `hermes_cli/doctor.py`：兼容 upstream provider catalog，同时保留 optional toolsets 降噪。

### Phase 4：worktree 验证

先做符号检查：

```bash
cd "$wt"
python - <<'PY'
from pathlib import Path
checks = {
  'run_agent.py': ['HermesCompat', 'def _custom_endpoint_headers', 'xiaomimimo.com'],
  'agent/auxiliary_client.py': ['HermesCompat', 'def _custom_endpoint_headers'],
  'hermes_cli/gateway.py': ['Refusing to stop the launchd gateway from inside a gateway-run terminal tool'],
  'hermes_cli/doctor.py': ['_optional_toolsets'],
  'package.json': ['basic-ftp'],
}
for f, needles in checks.items():
    txt = Path(f).read_text(errors='ignore')
    print('\n###', f)
    for n in needles:
        print(('OK ' if n in txt else 'MISS ') + n)
PY
```

再做语法和专项测试：

```bash
cd "$wt"
python -m py_compile \
  run_agent.py agent/auxiliary_client.py hermes_cli/doctor.py hermes_cli/gateway.py \
  cron/scheduler.py gateway/platforms/weixin.py model_tools.py \
  tools/cronjob_tools.py tools/send_message_tool.py

python -m pytest -q \
  tests/hermes_cli/test_doctor.py \
  tests/hermes_cli/test_gateway_service.py \
  tests/cron/test_scheduler.py \
  tests/gateway/test_weixin.py \
  tests/tools/test_cronjob_tools.py \
  tests/tools/test_send_message_tool.py \
  -o 'addopts='
```

通过后 commit 成一个可重放补丁：

```bash
git commit -am "chore(local): reapply protected patches on upstream main"
mkdir -p ~/.hermes/patch-backups
git format-patch -1 --stdout HEAD > ~/.hermes/patch-backups/hermes_upgrade_$(git rev-parse --short HEAD)_local_patches_$(date +%Y%m%d_%H%M%S).patch
```

### Phase 5：切主仓库

前提：worktree 验证通过。

```bash
cd ~/.hermes/hermes-agent

# 再 fetch 一次，防止演练期间 upstream 又前进。
git fetch origin main --prune

# 建安全 branch + stash 主仓库现场。
ts=$(date +%Y%m%d_%H%M%S)
git branch "backup/pre-upgrade-main-${ts}" HEAD
git stash push -u -m "pre-upgrade-main-${ts}"

# 主仓库先 fast-forward 到 upstream。
git merge --ff-only origin/main

# 再 cherry-pick 演练过的本地保护 patch commit。
git cherry-pick <worktree-local-patch-commit>
```

如果 `origin/main` 在切换过程中又前进：

```bash
git fetch origin main --prune
git branch "backup/pre-rebase-latest-$(date +%Y%m%d_%H%M%S)" HEAD
git rebase origin/main
```

然后必须重新跑 Phase 6 测试。

### Phase 6：主仓库验证

```bash
cd ~/.hermes/hermes-agent

git rev-parse --short HEAD
git rev-parse --short HEAD^
git rev-parse --short origin/main
git rev-list --left-right --count HEAD...origin/main
git status --short
```

期望：

- `git status --short` 为空
- `HEAD^ == origin/main` 或 `HEAD...origin/main` 显示本地只领先本地保护 patch，不落后

清 update cache 并看版本：

```bash
python - <<'PY'
from hermes_cli.main import _invalidate_update_cache
_invalidate_update_cache()
print('UPDATE_CACHE_INVALIDATED')
PY
hermes --version
```

如果 `hermes --version` 显示 `1 commit behind`，但 `git rev-list --left-right --count HEAD...origin/main` 是 `1 0`，说明它把本地保护 patch 当成本地领先导致显示混乱；清缓存后再看。最终以 git 为准。

重复 Phase 4 的 `py_compile` 和 pytest 专项集合。

### Phase 7：重启 gateway

只用 restart：

```bash
cd ~/.hermes/hermes-agent
before=$(launchctl print gui/$(id -u)/ai.hermes.gateway 2>/dev/null | awk '/pid =/{print $3; exit}' || true)
echo "BEFORE_PID=${before:-none}"
hermes gateway restart
```

然后轮询确认：

```bash
for i in $(seq 1 60); do
  launchctl print gui/$(id -u)/ai.hermes.gateway 2>/dev/null | egrep 'state =|pid =|last exit code' | head -10
  sleep 1
done
```

成功信号：

- `state = running`
- PID 变成新进程
- `last exit code = 75: EX_TEMPFAIL` 可以是正常 planned restart 信号，不等于失败
- 新进程命令类似：`python -m hermes_cli.main gateway run --replace`

注意：`hermes gateway restart` 可能中断当前微信会话，这是正常的；下一条消息应由新 gateway 接住。

### Phase 8：生产验证

#### 1. 主模型链路

```bash
cd ~/.hermes/hermes-agent
hermes chat -q '只回复OK' --yolo -Q
```

期望返回：`OK`。

#### 2. Aixj custom provider 解析

```bash
cd ~/.hermes/hermes-agent
python - <<'PY'
from hermes_cli.runtime_provider import resolve_runtime_provider
r = resolve_runtime_provider(requested='custom:aixj.vip')
print('provider=', r.get('provider'))
print('base_url=', r.get('base_url'))
print('api_mode=', r.get('api_mode'))
print('model=', r.get('model'))
PY
```

期望至少：

- `base_url = https://aixj.vip/v1`
- `api_mode = codex_responses`
- model 为当前配置模型（例如 `gpt-5.5`）

#### 3. Gateway 状态与日志

```bash
launchctl print gui/$(id -u)/ai.hermes.gateway 2>/dev/null | egrep 'state =|pid =|last exit code' | head -20
ps -p <pid> -o pid=,lstart=,etime=,command=
```

日志：

```bash
python - <<'PY'
from pathlib import Path
for f in ['agent.log','gateway.error.log','gateway.log']:
    p = Path.home()/'.hermes/logs'/f
    if not p.exists():
        continue
    lines = p.read_text(errors='ignore').splitlines()[-800:]
    hits = [l for l in lines if any(k in l for k in [
        'ERROR','Traceback','Timeout context manager','ret=-2',
        'Stopping gateway for restart','Cron ticker started'
    ])]
    print('\n###', f)
    for l in hits[-30:]:
        print(l[-500:])
PY
```

#### 4. Cron→Weixin 投递

先看 cron job 状态：

```python
cronjob(action='list')
```

如果 `last_delivery_error` 仍有：

- `Timeout context manager should be used inside a task`
- `iLink sendmessage error: ret=-2`

不要宣称 cron→Weixin 完全闭环。

`ret=-2` 可能是真 iLink 限流/拒发；如果当前会话能收发，说明 gateway 活着，但主动推送通道仍需单独排。

#### 5. Hindsight

如果当前环境不使用 Hindsight，**不要把 Hindsight retain 作为升级成功判据**。

如果当前环境仍使用 Hindsight，必须做真实 retain，不能只看 daemon：

```bash
lsof -i :9177
ps aux | grep 'hindsight-api' | grep -v grep
# 再通过 Hermes memory provider 工具或插件 API 做一次真实 hindsight_retain
```

## 成功判据

升级可判定成功需要：

- 主仓库切到最新 upstream，并只领先本地保护 patch（不落后）
- `git status --short` 干净
- 关键保护符号都在
- `py_compile` 通过
- 专项 pytest 通过（参考：`451 passed, 7 warnings`）
- gateway 重启后 launchd running，新 PID
- `hermes chat -q '只回复OK'` 返回 OK
- `custom:aixj.vip` runtime 解析为 `/v1` + `codex_responses`
- gateway 日志没有新的致命错误
- cron/Weixin 若仍 `ret=-2`，明确标为残留投递问题，不能算升级失败，也不能算投递闭环

## 回滚点

升级中会留下：

- `~/.hermes/patch-backups/hermes_pre_upgrade_*.patch`
- `~/.hermes/patch-backups/hermes_upgrade_*_local_patches_*.patch`
- `backup/pre-upgrade-main-*` branch
- `backup/pre-rebase-latest-*` branch（如果发生 rebase）
- `stash@{0}` 等 pre-upgrade stash

需要回滚时，先读这些，不要盲目 reset。

## 最小记忆版

以后升级 Hermes：

1. 备份主仓库 diff + meta。
2. 创建隔离 worktree 基于最新 `origin/main`。
3. 在 worktree `git apply --3way`，按语义合冲突。
4. 检查关键符号，跑 `py_compile` + 专项 pytest。
5. worktree commit 成一个本地保护 patch。
6. 主仓库建备份 branch + stash。
7. 主仓库 `merge --ff-only origin/main`，再 cherry-pick 保护 patch。
8. 如果 upstream 又前进，rebase 本地 patch 到最新 upstream，再重测。
9. 重启 gateway，只用 `hermes gateway restart`。
10. 验证 git、version、gateway、主模型、custom relay、cron/Weixin 日志。
11. 最终结论做 adversary review。
