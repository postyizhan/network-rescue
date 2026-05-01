# network-rescue

Detect network access failures during Claude Code sessions and propose mirror swaps or proxy configurations — primarily for developers in network-restricted environments.

[中文版 / Chinese version](./README.zh.md)

---

## What this is

A Claude Code skill that recognizes network access failures during development — `npm install` timeouts, `pip` connection resets, slow `git clone github.com`, `docker pull` failures — and proposes the right mirror source, proxy configuration, or known repair without the user having to remember which mirror to use or write the command themselves. The skill is **knowledge, not a service**: it teaches Claude to recognize the failure pattern and apply the correct fix using public open-source mirrors. It is not a VPN service or daemon.

## Install

Three install paths, in order of preference:

**A. Marketplace install (recommended)**

```
/plugin marketplace add postyizhan/network-rescue
/plugin install network-rescue@network-rescue
```

**B. Manual clone**

Clone the repo and copy `skills/network-rescue/` into your `~/.claude/skills/` directory.

**C. Single-file copy**

Copy `skills/network-rescue/SKILL.md` directly to `~/.claude/skills/network-rescue/SKILL.md`.

## What it covers

- `npm` / `pnpm` / `yarn` registry failures → `npmmirror` swap
- `pip` / `uv` / `poetry` index failures → Tsinghua / Aliyun / USTC mirror swap
- `git clone` / `git pull` failures on `github.com` → URL-prefix proxy (`ghfast.top`) or hostname swap (`kkgithub.com`)
- `docker pull` failures on `registry-1.docker.io` → mirror-prefixed image name (no daemon restart) or consent-gated `daemon.json` config

Cross-platform: Windows / macOS / Linux. See [SKILL.md](./skills/network-rescue/SKILL.md) for the actual repair recipes once published.

## What it does NOT do

**This skill never distributes VPN services, subscription URLs, or proxy nodes.** It configures public open-source mirrors (npmmirror.com, Tsinghua / Aliyun / USTC PyPI, gh-proxy.com, daocloud.io, etc.) and detects the presence of any local proxy that the user has already configured.

## License

MIT — see [LICENSE](./LICENSE).

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for scope policy and how to propose new mirrors. Long story short: PRs that add subscription URLs, VPN tool advocacy, or Anthropic API proxy advice will be closed without merge.
