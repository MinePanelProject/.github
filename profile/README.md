<div align="center">
  <img src="https://minepanel.xyz/og.png" alt="MinePanel - self-hosted Minecraft server management" width="100%" />
</div>

<br/>

<div align="center">

**Self-hosted Minecraft server management.**
Your infrastructure, your data, your servers. No required cloud. No lock-in.

🌐 [minepanel.xyz](https://minepanel.xyz) · 🖥️ [app.minepanel.xyz](https://app.minepanel.xyz) · 📋 [Roadmap](https://minepanel.xyz/#roadmap) · 🚀 [Quick start](https://github.com/MinePanelProject/minepanel-backend#quick-start)

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fminepanel.xyz\&style=flat-square\&label=minepanel.xyz\&color=55d94a)](https://minepanel.xyz)
[![Stars](https://img.shields.io/github/stars/MinePanelProject/minepanel-backend?style=flat-square\&label=stars\&color=69f45a)](https://github.com/MinePanelProject/minepanel-backend/stargazers)
[![Open issues](https://img.shields.io/github/issues/MinePanelProject/minepanel-backend?style=flat-square\&label=open%20issues\&color=f5c451)](https://github.com/MinePanelProject/minepanel-backend/issues)
[![Backend](https://img.shields.io/badge/backend-pre--1.0-yellow?style=flat-square)](https://minepanel.xyz/#roadmap)
[![PWA](https://img.shields.io/badge/PWA-live-55d94a?style=flat-square)](https://app.minepanel.xyz)

</div>

---

## What is MinePanel?

MinePanel is a self-hosted Minecraft server management platform built around one principle: **the infrastructure stays yours.**

The backend runs on your own hardware and manages Minecraft servers through Docker, while the hosted PWA connects **directly from the browser to your MinePanel instance**. No MinePanel cloud proxies your API, stores your credentials, or sits between you and your servers.

* **Docker-native**: every Minecraft server runs in its own managed container
* **Admins and players**: one panel, two perspectives, with infrastructure and server management for admins and server-specific activity and statistics for players
* **Multi-backend PWA**: manage multiple independent MinePanel installations from [app.minepanel.xyz](https://app.minepanel.xyz)
* **Secure authentication**: sessions, 2FA, Google sign-in, account recovery and admin approval
* **Granular access control**: ADMIN / MOD / USER roles, per-server permissions and OPEN / REQUEST / PRIVATE access
* **Real-time monitoring**: host CPU, RAM and disk telemetry over authenticated WebSockets

## Repositories

| Repo | What it is | Status |
|------|------------|--------|
| [minepanel-backend](https://github.com/MinePanelProject/minepanel-backend) | NestJS API, authentication, authorization, Docker orchestration and server lifecycle | ● Active, pre-1.0 |
| [minepanel-pwa](https://github.com/MinePanelProject/minepanel-pwa) | Hosted React PWA for managing self-hosted MinePanel backends | ● Live |
| [minepanel-site](https://github.com/MinePanelProject/minepanel-site) | Public website, documentation surface and live roadmap | ● Active |
| minepanel-mobile | Future KMP mobile client for iOS and Android | ○ Planned |

Deployment instructions live in the [backend quick start](https://github.com/MinePanelProject/minepanel-backend#quick-start); each repository's README and `docs/` hold its own documentation. There is no stable semver release yet; `edge` from `master` is the current channel.

---

*Not affiliated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB.*
