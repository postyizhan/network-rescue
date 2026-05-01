# network-rescue（网络故障修复 skill）

在 Claude Code 会话里识别网络访问失败、提出镜像源切换或代理配置建议——面向受限网络环境的开发者。

[English version](./README.md)

---

## 这是什么

一个 Claude Code skill，专门识别开发过程中常见的网络访问失败——`npm install` 超时、`pip` 连接被重置、`git clone github.com` 龟速、`docker pull` 失败——然后给出对应的镜像源切换、代理配置或已知修复方案，不用你自己记住哪个镜像该用、命令该怎么写。

skill 的本质是**知识，不是服务**：它教 Claude 识别失败模式，然后用公开的开源镜像源去修。它不是一个 VPN 服务、也不是一个常驻进程。

## 安装

三种路径，按推荐顺序：

**A. Marketplace 安装（推荐）**

```
/plugin marketplace add postyizhan/network-rescue
/plugin install network-rescue@network-rescue
```

**B. 手动克隆**

克隆仓库后，把 `skills/network-rescue/` 复制到 `~/.claude/skills/` 下。

**C. 单文件拷贝**

把 `skills/network-rescue/SKILL.md` 直接拷到 `~/.claude/skills/network-rescue/SKILL.md`。

## 覆盖范围

- `npm` / `pnpm` / `yarn` registry 失败 → 切 `npmmirror`
- `pip` / `uv` / `poetry` 索引失败 → 切清华 / 阿里云 / 中科大镜像
- `git clone` / `git pull` 在 `github.com` 失败 → URL 前缀代理（`ghfast.top`）或域名替换（`kkgithub.com`）
- `docker pull` 在 `registry-1.docker.io` 失败 → 镜像前缀镜像名（无需重启 daemon）或经用户同意后改 `daemon.json`

跨平台：Windows / macOS / Linux。skill 发布后，实际修复 recipe 在 [SKILL.md](./skills/network-rescue/SKILL.md)。

## 不做什么

**本 skill 不分发任何 VPN 服务、订阅链接或代理节点。** 它仅配置公开开源镜像（npmmirror.com、清华 / 阿里云 / 中科大 PyPI、gh-proxy.com、daocloud.io 等），并探测用户**已自行配置**的本地代理是否在监听。

## License

MIT — 见 [LICENSE](./LICENSE)。

## 贡献

查看 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解项目范围与新增镜像源的流程。简而言之：PR 里出现订阅链接、VPN 工具推广、或 Anthropic API 代理建议，会被直接关闭。
