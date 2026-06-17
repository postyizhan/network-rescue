# Contributing to network-rescue

Thanks for taking a look — this short document explains what kind of contributions fit the project, what does not, and how to propose changes. Reading this before opening a large PR will save everyone time.

## Scope of network-rescue

`network-rescue` is a Claude Code skill that recognizes network access failures (`ECONNRESET`, `ETIMEDOUT`, `Could not resolve host`, slow `git clone github.com`, `docker pull` TLS handshake timeouts) during a coding session and proposes the right repair: a swap to a public open-source mirror (npmmirror, Tsinghua / Aliyun / USTC PyPI, gh-proxy, daocloud), a session-scope local-proxy configuration, or a documented manual workaround. Repairs are reversible by default — global config writes (`~/.npmrc`, `~/.gitconfig`, `daemon.json`) require explicit per-action user consent.

## What we do not accept in PRs

These are bright lines. Please do not propose:

- **Subscription URLs, proxy node lists, or "free proxy" lists in any file of this repo.** This repo only references public open-source package mirrors (npmmirror, Tsinghua PyPI, gh-proxy, daocloud, etc.) — proxy distribution data is a different category and is not in scope.
- **Auto-edit `/etc/hosts`** as a github access fix. Too invasive. Use URL-prefix proxies (e.g. `ghfast.top`) or hostname swaps (`kkgithub.com`) instead.
- **Auto-modify global config without per-action consent.** Every write to `~/.npmrc`, `~/.gitconfig`, `daemon.json`, `sources.list`, `~/.cargo/config.toml`, etc. must be explicitly confirmed by the user in-session. Don't introduce silent global writes.

PRs that touch any of the above will be closed without merge. Feel free to discuss in an issue first if you think there is a legitimate edge case.

## How to propose a new mirror

Mirror lifecycles are volatile (the docker mirror collapse in 2024-06 is the cautionary tale). The skill deliberately keeps **one canonical primary** per section (§npm / §pip / §git / §docker) and, for the volatile sets (GitHub proxies, Docker mirrors), points at a **live status source** (`ghproxy.link`, `dongyubin/DockerHub`) rather than enumerating domains that go stale. A capable model already knows the well-known mirror URLs — the skill's job is recognition, safety discipline, and freshness, not being a mirror catalog.

To propose changing a mirror:

1. Open an issue with the mirror URL and a reproducible `curl --head --max-time 5` (or `curl --max-time 5 -o /dev/null -w '%{http_code} %{time_total}s\n' <url>`) showing the current status.
2. For a new **primary**, wait at least one week of stable response before PR — we guard against flash-in-the-pan deployments.
3. Prefer a live-status pointer over a long inline table. Only change the canonical primary if the current one is consistently failing; don't grow a section into a list of alternates the model can already supply.

If a mirror has died, same path: open an issue with the failing `curl`, then PR `SKILL.md` to swap the primary or update the pointer.

## Why this scope

Keeping the skill focused on public open-source mirrors and local proxy detection is what lets it stay listable on GitHub and on community / official Claude Code marketplaces. Expanding into subscription distribution would risk delisting and is not the problem this skill is trying to solve. Thank you for respecting the boundaries.
