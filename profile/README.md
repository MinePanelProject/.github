<div align="center">
  <img src="https://minepanel.xyz/og.png" alt="MinePanel - self-hosted Minecraft server management" width="100%" />
</div>

<br/>

<div align="center">

**Self-hosted Minecraft server management.**
Your infrastructure, your data, your servers. No required cloud. No lock-in.

🌐 [minepanel.xyz](https://minepanel.xyz) · 🖥️ [app.minepanel.xyz](https://app.minepanel.xyz) · 📋 [Roadmap](https://minepanel.xyz/#roadmap)

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fminepanel.xyz\&style=flat-square\&label=minepanel.xyz\&color=55d94a)](https://minepanel.xyz)
[![Stars](https://img.shields.io/github/stars/MinePanelProject/minepanel-backend?style=flat-square\&label=stars\&color=69f45a)](https://github.com/MinePanelProject/minepanel-backend/stargazers)
[![Open issues](https://img.shields.io/github/issues/MinePanelProject/minepanel-backend?style=flat-square\&label=open%20issues\&color=f5c451)](https://github.com/MinePanelProject/minepanel-backend/issues)
[![Backend](https://img.shields.io/badge/backend-v1.0%20RC-yellow?style=flat-square)](https://minepanel.xyz/#roadmap)
[![PWA](https://img.shields.io/badge/PWA-live-55d94a?style=flat-square)](https://app.minepanel.xyz)

</div>

---

## What is MinePanel?

MinePanel is a self-hosted Minecraft server management platform built around one principle: **the infrastructure stays yours.**

The backend runs on your own hardware and manages Minecraft servers through Docker, while the hosted PWA connects **directly from the browser to your MinePanel instance**. No MinePanel cloud proxies your API, stores your credentials, or sits between you and your servers.

* **Docker-native** - every Minecraft server runs in its own managed container
* **Multi-backend PWA** - manage multiple independent MinePanel installations from [app.minepanel.xyz](https://app.minepanel.xyz)
* **Secure authentication** - sessions, 2FA, Google sign-in, account recovery and admin approval
* **Granular access control** - ADMIN / MOD / USER roles, per-server permissions and OPEN / REQUEST / PRIVATE access
* **Real-time monitoring** - host CPU, RAM and disk telemetry over authenticated WebSockets
* **Simple deployment** - Docker Compose, PostgreSQL, automatic migrations and Caddy HTTPS included

## Quick start

```bash
curl -fsSLO https://raw.githubusercontent.com/MinePanelProject/minepanel-backend/master/docker-compose.yml
curl -fsSLO https://raw.githubusercontent.com/MinePanelProject/minepanel-backend/master/.env.example
curl -fsSLO https://raw.githubusercontent.com/MinePanelProject/minepanel-backend/master/Caddyfile

cp .env.example .env
```

Configure `.env`, select the current `edge` backend image, then:

```bash
docker compose pull
docker compose up -d
```

> Full deployment guide and live roadmap: [minepanel.xyz](https://minepanel.xyz)

## Repositories

| Repo                                                                       | What it is                                                                           | Status    |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------- |
| [minepanel-backend](https://github.com/MinePanelProject/minepanel-backend) | NestJS API, authentication, authorization, Docker orchestration and server lifecycle | ● Active  |
| [minepanel-pwa](https://github.com/MinePanelProject/minepanel-pwa)         | Hosted React PWA for managing self-hosted MinePanel backends                         | ● Active  |
| [minepanel-site](https://github.com/MinePanelProject/minepanel-site)       | Public website, documentation surface and live roadmap                               | ● Active  |
| minepanel-mobile                                                           | Future KMP mobile client for iOS and Android                                         | ○ Planned |

---

*Not affiliated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB.*
