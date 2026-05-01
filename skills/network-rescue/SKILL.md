---
name: network-rescue
description: >-
  ALWAYS invoke this skill when ECONNRESET, ETIMEDOUT, "Could not resolve host", or "Connection timed out" appears during npm install, pip install, git clone, or docker pull. Detects network failures and proposes China-friendly mirror swaps (npmmirror, Tsinghua/Aliyun/USTC PyPI, gh-proxy, daocloud) or session-scope local-proxy. Also invoke for npm 慢, GitHub 装不上, pip 装不上, docker pull 失败. Proposes reversible session-scope repairs first; asks before any global config write.
---

# network-rescue

Detect network failures during a coding session and propose the right repair: a mirror swap, a session-scope proxy configuration, or a documented manual workaround. This skill is **knowledge, not a service** — it teaches Claude to recognize the failure pattern and apply the correct fix using public open-source mirrors.

## Out of scope — refuse these asks

This skill ALWAYS refuses the following. If the user asks for any of these, decline and quote the relevant line:

- **Auto-edit `/etc/hosts`** — too invasive; refuse and propose URL-prefix proxies (e.g. `ghfast.top`) or hostname swaps (`kkgithub.com`) instead.
- **Auto-modify global config** (`~/.npmrc`, `~/.gitconfig`, `daemon.json`, `sources.list`, `~/.cargo/config.toml`) without explicit per-action user consent — every global write must be confirmed by the user in-session.

When refusing, name what is out of scope and (where useful) what the in-scope alternative is.

## Dispatch — pick the section by error pattern

When you see ANY of these patterns in the conversation, jump to the section in the right column.

| Trigger pattern | Tool | Section |
|---|---|---|
| `npm ERR! code ECONNRESET` / `ETIMEDOUT` / `request to https://registry.npmjs.org/` failed / `read ETIMEDOUT` | npm / pnpm / yarn | §npm |
| pip `WARNING: Retrying` / `ReadTimeoutError` / `Could not fetch URL https://pypi.org/simple/` / `MaxRetryError` / `socket.gaierror` | pip / uv / poetry | §pip |
| git `fatal: unable to access 'https://github.com/'` / `Could not resolve host: github.com` / `Connection timed out` after `Connecting to github.com` / `RPC failed; HTTP 503` / `fetch-pack: unexpected disconnect` | git | §git |
| docker `net/http: TLS handshake timeout` / `dial tcp ... i/o timeout` against `registry-1.docker.io` / `connect: connection refused` (with `tcp 0.0.0.0:443`) | docker | §docker |
| User mentions `npm 慢`, `GitHub 装不上`, `pip 装不上`, `docker pull 失败`, or generally describes "registry timeout" / "package install slow" without a specific tool | (figure out which tool) | §dispatch |

If none of these match, this skill is the wrong skill — yield to whatever else is appropriate.

## §npm

When npm / pnpm / yarn fails on `registry.npmjs.org`, propose this — in this order:

1. **Run-time flag, session-scope (preferred — zero state change).** Emit one line for the detected tool:

   ```bash
   # npm
   npm install --registry=https://registry.npmmirror.com

   # pnpm
   pnpm install --registry=https://registry.npmmirror.com

   # yarn 1.x
   yarn install --registry https://registry.npmmirror.com
   ```

   yarn berry (2+) reads `.yarnrc.yml` only — there is no clean session-scope flag. Tell the user that and stop; do not edit `.yarnrc.yml` without consent.

2. **If `npmmirror` itself fails or is slow,** fall through to one of these — pick by latency, do not chain all of them automatically:

   | Mirror | URL | Notes |
   |---|---|---|
   | **npmmirror (primary)** | `https://registry.npmmirror.com` | Taobao successor, maintained by Alibaba; pre-built node-gyp binaries |
   | Tencent Cloud | `https://mirrors.tencent.com/npm/` | Stable second choice |
   | Huawei Cloud | `https://repo.huaweicloud.com/repository/npm/` | Stable second choice |

3. **Do NOT** edit `~/.npmrc` or run `npm config set registry ...` without asking the user — that is a global write and must go through the global-config consent rule from "Out of scope" above.

## §pip

When pip / uv / poetry fails on `pypi.org` or `files.pythonhosted.org`, propose this — in this order:

1. **Run-time flag, session-scope (preferred).** Emit one line for the detected tool:

   ```bash
   # pip — primary
   pip install -i https://pypi.tuna.tsinghua.edu.cn/simple --trusted-host pypi.tuna.tsinghua.edu.cn <pkg>

   # uv
   uv pip install --index-url https://pypi.tuna.tsinghua.edu.cn/simple <pkg>

   # poetry — env-var, current shell only
   POETRY_PYPI_MIRROR_URL=https://pypi.tuna.tsinghua.edu.cn/simple poetry install
   ```

   Use `--trusted-host` ONLY for the curated set in the table below — never for arbitrary user-supplied URLs.

2. **Mirror table** (use first; fall through if needed):

   | Mirror | URL | `--trusted-host` value | Notes |
   |---|---|---|---|
   | **Tsinghua TUNA (primary)** | `https://pypi.tuna.tsinghua.edu.cn/simple` | `pypi.tuna.tsinghua.edu.cn` | Sync every 5 min. Does NOT serve EU users. |
   | Aliyun | `https://mirrors.aliyun.com/pypi/simple/` | `mirrors.aliyun.com` | Stable second choice |
   | USTC | `https://pypi.mirrors.ustc.edu.cn/simple` | `pypi.mirrors.ustc.edu.cn` | Stable second choice |

3. **Do NOT** edit `~/.pip/pip.conf` (Linux/macOS) or `%APPDATA%\pip\pip.ini` (Windows) or run `pip config set global.index-url ...` without consent — that is a global write.

## §git

When `git clone` / `git pull` fails on `github.com`, propose one of three paths — in this order:

1. **URL-prefix proxy, no config change** (preferred for HTTPS-cloned repos):

   ```bash
   # instead of:  git clone https://github.com/user/repo
   git clone https://ghfast.top/https://github.com/user/repo
   ```

   github proxies rotate domains frequently. If `ghfast.top` is unreachable, consult `https://ghproxy.link/` for the currently working set — do NOT hardcode a single proxy here. Other historically-working domains: `gh-proxy.com`, `ghproxy.vip`, `githubproxy.cc`.

2. **Hostname swap (mirror, not proxy):**

   ```bash
   git clone https://kkgithub.com/user/repo
   # also: replace raw.githubusercontent.com → raw.kkgithub.com for raw blobs
   ```

3. **Session-scope local-proxy via `git -c` (one-off, no state change)** — only if the user already has a local HTTP/SOCKS proxy listening (see §proxy for port detection):

   ```bash
   # SOCKS5 (e.g. local proxy on port 7897)
   git -c http.proxy=socks5://127.0.0.1:7897 \
       -c https.proxy=socks5://127.0.0.1:7897 \
       clone https://github.com/user/repo

   # HTTP variant
   git -c http.proxy=http://127.0.0.1:7897 clone https://github.com/user/repo
   ```

4. **Note:** github proxies and hostname mirrors above support **HTTPS only**. SSH-cloned repos (`git@github.com:user/repo.git`) cannot use them and would need an SSH-on-port-443 setup, which is out of scope.

## §docker

When `docker pull` fails on `registry-1.docker.io`, propose this — in this order:

1. **No-restart workaround FIRST** (preferred — avoids `daemon.json` editing entirely):

   ```bash
   # Pull from a mirror-prefixed image name, then re-tag locally.
   docker pull docker.m.daocloud.io/library/nginx:latest
   docker tag docker.m.daocloud.io/library/nginx:latest nginx:latest
   ```

   Use `library/` for official images (`nginx`, `redis`, `python` …); for user-namespaced images use the user prefix instead (`docker.m.daocloud.io/<user>/<image>`).

   Currently-working mirror set (verified 2026-05-01; **set is volatile post-2024-06**):

   | Mirror | URL | Notes |
   |---|---|---|
   | **DaoCloud (primary)** | `https://docker.m.daocloud.io` | Free tier; widely used |
   | dockerproxy.net | `https://dockerproxy.net` | Working alternative |
   | 1ms.run | `https://docker.1ms.run` | Working alternative |

   If all three are unreachable, [dongyubin/DockerHub](https://github.com/dongyubin/DockerHub) maintains an actively-updated working list — point the user there instead of guessing.

2. **Persistent `daemon.json` mirror config** is gated by the global-config-consent rule from "Out of scope" above — do NOT propose it without asking. When the user opts in:

   - **Linux:** `/etc/docker/daemon.json`. After editing, run `sudo systemctl daemon-reload && sudo systemctl restart docker`. Backup the file first; validate JSON before mv; emit the rollback command (`sudo mv /etc/docker/daemon.json.bak /etc/docker/daemon.json && sudo systemctl restart docker`) immediately.
   - **Docker Desktop (Windows / macOS):** Settings → Docker Engine — edit JSON in the GUI, click Apply & Restart. The Linux command-line restart steps do NOT apply inside the Docker Desktop VM.

   Minimal `daemon.json` insertion (preserve any existing keys the user already has):

   ```json
   {
     "registry-mirrors": ["https://docker.m.daocloud.io"]
   }
   ```

3. **Anti-signal — do NOT trigger this section on:** `manifest unknown` (image truly missing), `unauthorized` without timeout (auth issue), `no space left on device` (disk full).

## §proxy

For tool-neutral local-proxy detection — when a repair path needs `127.0.0.1:<port>`:

1. **Probe these common ports:** `7890`, `7891`, `7897`, `1087`, `10809`, `8080`. The first port that accepts a TCP connection is the candidate.

   ```bash
   # bash / zsh / Git Bash on Windows
   for p in 7890 7891 7897 1087 10809 8080; do
     (echo > /dev/tcp/127.0.0.1/$p) >/dev/null 2>&1 \
       && echo "PORT $p open" \
       || echo "PORT $p closed"
   done
   ```

   ```powershell
   # PowerShell
   foreach ($p in 7890,7891,1087,10809,8080) {
     $r = Test-NetConnection -ComputerName 127.0.0.1 -Port $p -WarningAction SilentlyContinue
     if ($r.TcpTestSucceeded) { "PORT $p open" } else { "PORT $p closed" }
   }
   ```

2. **When a proxy is detected, emit platform-tagged env-var snippets — current shell only.** Do NOT write to persistent shell config (`.bashrc`, `.zshrc`, PowerShell profile).

   ```powershell
   # Windows PowerShell
   $env:HTTPS_PROXY = "http://127.0.0.1:<port>"
   $env:HTTP_PROXY  = "http://127.0.0.1:<port>"
   ```

   ```cmd
   :: Windows cmd
   set HTTPS_PROXY=http://127.0.0.1:<port>
   set HTTP_PROXY=http://127.0.0.1:<port>
   ```

   ```bash
   # macOS / Linux / Git Bash
   export HTTPS_PROXY=http://127.0.0.1:<port>
   export HTTP_PROXY=http://127.0.0.1:<port>
   ```

3. **Tool neutrality.** Refer only to "a local HTTP/SOCKS proxy on port X". Do not name the application that put the proxy there.

## §dispatch

When the user describes a symptom in Chinese without naming a tool, route by keyword:

- `npm 慢` → §npm
- `GitHub 装不上`, `git clone 卡住` → §git
- `pip 装不上`, `pip 超时` → §pip
- `docker pull 失败` → §docker

If unclear, ask one question: which command did you just run?
