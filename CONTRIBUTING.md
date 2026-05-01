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

Mirror lifecycles are volatile (the docker mirror collapse in 2024-06 is the cautionary tale). Mirror tables live inline in `skills/network-rescue/SKILL.md` (per-section: §npm / §pip / §git / §docker). To propose adding or removing a mirror:

1. Open an issue with the mirror URL and a reproducible `curl --head --max-time 5` (or `curl --max-time 5 -o /dev/null -w '%{http_code} %{time_total}s\n' <url>`) showing the current status.
2. For additions, wait at least one week of stable response before PR — we are guarding against flash-in-the-pan deployments.
3. Open a PR editing the relevant inline mirror table in `SKILL.md`. Keep tables small (3 entries per section is a soft ceiling) — if a section grows past that, the right move is to split into a `references/mirror_catalog_*.md` file rather than grow the inline table.

If a mirror has died, same path: open an issue with the failing `curl`, then PR the SKILL.md table to drop or annotate the entry.

## Why this scope

Keeping the skill focused on public open-source mirrors and local proxy detection is what lets it stay listable on GitHub and on community / official Claude Code marketplaces. Expanding into subscription distribution would risk delisting and is not the problem this skill is trying to solve. Thank you for respecting the boundaries.
