<div align="center">
  <img src="https://minepanel.xyz/og.png" alt="MinePanel - self-hosted Minecraft server management" width="100%" />
</div>

<br/>

<div align="center">

**Self-hosted Minecraft server management.**
One `docker compose up` brings up the full stack on your own hardware. No cloud. No lock-in.

🌐 [minepanel.xyz](https://minepanel.xyz) · 📋 [Roadmap](https://minepanel.xyz/#roadmap) · 🐙 [Site repo](https://github.com/MinePanelProject/minepanel-site)

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fminepanel.xyz&style=flat-square&label=minepanel.xyz&color=55d94a)](https://minepanel.xyz)
[![Stars](https://img.shields.io/github/stars/MinePanelProject/minepanel-backend?style=flat-square&label=stars&color=69f45a)](https://github.com/MinePanelProject/minepanel-backend/stargazers)
[![Open issues](https://img.shields.io/github/issues/MinePanelProject/minepanel-backend?style=flat-square&label=open%20issues&color=f5c451)](https://github.com/MinePanelProject/minepanel-backend/issues)
[![Phase 1.5](https://img.shields.io/badge/Phase%201.5-In%20Progress-yellow?style=flat-square)](https://minepanel.xyz/#roadmap)

</div>

---

## What is MinePanel?

MinePanel lets you spin up and manage Minecraft servers from a clean web dashboard running entirely on your own hardware.

- **Docker-native** - each server runs in an isolated container, rootful by default; rootless via `DOCKER_SOCKET`
- **Multi-backend** - the hosted dashboard at [app.minepanel.xyz](https://app.minepanel.xyz) connects to any number of independent self-hosted instances (hosted auth design still pending)
- **Automatic HTTPS** - Caddy included in `docker-compose.yml`, just set your domain
- **Role system** - ADMIN / MOD / USER with granular per-server permissions
- **Real-time** - host metrics (CPU, RAM, disk) via WebSocket; per-server stats and console logs land in later phases

## Quick start

```bash
git clone https://github.com/MinePanelProject/minepanel-backend
cd minepanel-backend
cp .env.example .env
docker compose up -d
```

> Full setup guide and live roadmap: [minepanel.xyz](https://minepanel.xyz)

## Repositories

| Repo | What it is | Status |
|------|-----------|--------|
| [minepanel-backend](https://github.com/MinePanelProject/minepanel-backend) | NestJS REST + WebSocket API - auth, Docker containers, server lifecycle | ● Active |
| [minepanel-site](https://github.com/MinePanelProject/minepanel-site) | Static landing page, deployed on Cloudflare Pages | ● Active |
| [minepanel-pwa](https://github.com/MinePanelProject/minepanel-pwa) | Hosted web dashboard / installable PWA (static React SPA) at app.minepanel.xyz - multi-backend, connects to any self-hosted instance | ● Active |
| minepanel-mobile | KMP app (iOS & Android) - player portal, push notifications, playtime | ○ Planned |

---

*Not affiliated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB.*
