---
name: network-rescue
description: >-
  ALWAYS invoke when ECONNRESET, ETIMEDOUT, "Could not resolve host", or "Connection timed out" appears during npm install, pip install, git clone, or docker pull — also for npm 慢, GitHub 装不上, pip 装不上, docker pull 失败. The cause is China network access to npmjs / pypi / github / dockerhub; the fix is a mirror swap or a session-scope local proxy. Prefer reversible session-scope repairs; ask before any global config write.
---

# network-rescue

You already know how to swap an npm registry or a pip index — that part isn't why this exists. This skill covers what you'd get *wrong* from memory: which proxy/mirror is alive today, and how to repair without making a mess.

## How to behave

- **Session-scope first.** A run-time flag or current-shell env var — never a global config write. `npm config set`, `~/.npmrc`, `~/.gitconfig`, `daemon.json`, `pip config set`, `/etc/hosts` all require explicit per-action consent (and `/etc/hosts` you should just refuse — offer a mirror or proxy instead).
- **Verify before claiming success.** Re-run the failed command, or a cheap probe (`git ls-remote`, `npm ping`, `curl --head --max-time 5 <url>`). Still failing → next option, not a retry of the same one.

## Mirrors — canonical defaults

- **npm / pnpm / yarn** → `https://registry.npmmirror.com`  (yarn berry 2+ has no session flag, it only reads `.yarnrc.yml` — say so, don't edit it)
- **pip / uv / poetry** → `https://pypi.tuna.tsinghua.edu.cn/simple`  (use `--trusted-host` only for the mirror host, never an arbitrary URL)

Slow? Fall through to another well-known mirror by latency — you know them.

## The volatile ones — DON'T trust your memory

GitHub proxies and Docker mirrors rotate and die; the 2024-06 Docker mirror collapse killed most of the ones you'd remember. Any specific domain in your training data is probably dead now.

- **git clone github.com** → URL-prefix proxy `https://<proxy>/https://github.com/...`, or hostname swap `kkgithub.com`. Get a *currently-live* proxy domain from **`https://ghproxy.link/`** — do not hardcode one from memory. All HTTPS-only; none of them fix an SSH remote.
- **docker pull** → pull a mirror-prefixed name and re-tag, no `daemon.json` edit: `docker pull docker.m.daocloud.io/library/nginx && docker tag … nginx`. If that mirror is dead, get the current list from **github.com/dongyubin/DockerHub**. (Persistent `daemon.json` mirror is the consent-gated fallback; on Docker Desktop you edit it via Settings → Docker Engine, not a CLI restart.)

## Don't misfire

Not network problems — do **not** apply a mirror: docker `manifest unknown` (image missing), `unauthorized` without a timeout (auth), `no space left on device` (disk).

## Local proxy — only if the user already runs one

Probe `7890 7891 7897 1087 10809 8080`; first open TCP port wins. Then set current-shell `HTTPS_PROXY` / `HTTP_PROXY` (or `git -c http.proxy=…` for a one-off clone) — never write it to a shell profile.
