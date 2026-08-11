<div align="center">
  <img src="https://minepanel.xyz/og.png" alt="MinePanel" width="100%" />
</div>

<br/>

<div align="center">

**Open-source, self-hosted Minecraft server management panel.**
One `docker compose up` brings up the full stack on your own hardware. No cloud. No lock-in.

🌐 [minepanel.xyz](https://minepanel.xyz) &nbsp;·&nbsp; 📋 [Roadmap](https://minepanel.xyz/#roadmap)

![Phase 1 - WIP](https://img.shields.io/badge/Phase%201-Work%20in%20Progress-yellow?style=flat-square)

</div>

---

## Repositories

| Repo | Description | Status |
|------|-------------|--------|
| [minepanel-backend](https://github.com/MinePanelProject/minepanel-backend) | NestJS REST + WebSocket API. Manages auth, Docker containers, server lifecycle. | 🟡 Active |
| [minepanel-site](https://github.com/MinePanelProject/minepanel-site) | Static landing page for minepanel.xyz. Deployed on Cloudflare Pages, auto-deploys from `main`. | 🟡 Active |
| minepanel-frontend | React dashboard - multi-backend, connects to any self-hosted instance. | 🔜 Planned |
| minepanel-mobile | KMP cross‑platform mobile app (iOS & Android) – player portal: browse servers, request access, view profiles & playtime, and get push notifications. | 🔜 Planned |

---

## What is MinePanel?

MinePanel lets you spin up and manage Minecraft servers from a clean web dashboard running entirely on your own hardware.

- **Docker-native** - each server runs in an isolated container, rootless by default
- **Multi-backend** - the hosted frontend at [minepanel.xyz](https://minepanel.xyz) connects to any number of independent self-hosted instances
- **Automatic HTTPS** - Caddy is included in `docker-compose.yml`, just set your domain
- **Role system** - ADMIN / MOD / USER with granular per-server permissions
- **Real-time** - live server stats, console logs, and host metrics via WebSocket

---

*Not affiliated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB.*
