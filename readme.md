<p align="center">
  <img src="fridayprofile.png" alt="Friday">
</p>

# Friday
Friday is my personal AI. <br>it learns reusable procedures (skills) from completed tasks and stores persistent memory, <br>learns how to do the work correctly, and it can do basically anything. 
<br> The whole architecture is based on the [hermes-agent](https://hermesagent.com/).


---

## 1. Overview

```
          ┌──────────── Channels ───────────┐
 Me   ──▶ │ Desktop app · Telegram · Discord │
          │ Voice (STT/TTS) · Email · Console│
          └───────────────┬─────────────────┘
                          ▼
              ┌───────────────────────┐
              │  Friday VPS (core)    │
              │  gateway + serve      │
              │  agent + memory       │
              │  skills·plugins·cron  │
              └──────────┬────────────┘
                         │ Tailscale (key-based SSH)
     ┌──────────┬────────┼─────────────┬─────────────────┬───────────┬─────────┐
     ▼          ▼        ▼             ▼                 ▼           ▼         ▼
  Computer1 Computer2 Computer3   MiniHost(Pi 4b)     Main VPS     Phone   Sibling's PC
```

## 2. Core host

| Item | Value |
|---|---|
| Host | `vps from ovhcloud.com` |
| OS | Debian 13 |
| Access | SSH via tailnet only · `ufw` · `fail2ban` |
| Runtime home | `~/.hermes/` |

### systemd services

| Service | Role |
|---|---|
| `hermes-gateway` | Messaging platform integration (Telegram, Discord, …) |
| `hermes-serve` | Backend for the desktop app, exposed on tailnet |
| `friday-console` | Live web console for sessions and chatting |
| `friday-stt` | Local speech transcription for voice messages(faster-whisper, loopback only, stt fallback #3) |
| `stt-tunnel` | SSH tunnel → STT service on the main VPS (stt fallback #2) |
| `discord-friday` | Friday's Discord bot |
| `nginx` | Console reverse proxy |
| `tailscaled` | Tailnet node |

## 3. The "brain"

| Component | Path | Purpose |
|---|---|---|
| Identity | `~/.hermes/SOUL.md` | Personality, written by me |
| Config | `~/.hermes/config.yaml` | Models, providers, platforms, tools (dated backups alongside) |
| Memory | `~/.hermes/memories/` | Stable facts about me and the environment, loaded every session |
| Skills | `~/.hermes/skills/` | Reusable procedures, loaded only when relevant |
| Plugins | `~/.hermes/plugins/` | `adaptive-reasoning`, `camofox`, `google`, `homeassistant`, … |
| Cron | `~/.hermes/cron/` | Scheduled jobs for Friday to do |
| State | `~/.hermes/state.db` | Sessions and history (SQLite; the console reads it read-only) |
| Kanban | `~/.hermes/kanban.db` | Tracked tasks |

### Models
> Renamed internally, simply for fun.

| Name | Use | Real model name |
|---|---|---|
| **Friday-super** | the biggest, for heavy work | Kimi K3.1 Pro |
| **Friday-os** | Default (OS = "Operating System") | GLM 5.3 Flash |
| **Friday-relax** | light, simple tasks | Deepseek v4.1 Flash |
| +*Friday-auto** | Auto mode: a decision model picks the best one for the task | Saif 2B |

The `adaptive-reasoning` plugin scales reasoning effort to the task. <br>
All models are being served by [berget.ai](https://berget.ai), which if their claims are true, they're the greenest AI company!!

## 4. Channels

- **Desktop app** → `hermes-serve` on the tailnet.
- **Telegram** → My telegram's DM.
- **Discord** → `discord-friday`.
- **Voice** → `vps_stt.sh` → Groq → `stt-tunnel:8124` → `friday-stt:8123` → `local_stt.py`. TTS: `it-IT-GiuseppeMultilingualNeural`.
- **Email** → `friday@uzif.net` (himalaya).
- **Web console** → web-dashboard.
- **A2A** → agent-to-agent conversations.

## 5. Operating principles

1. **Investigate before touching**: no blind destructive changes.
2. **Reversibility**: back up before changing things.
3. **Verify afterwards**: services up, no new errors.
4. **If something live breaks**: revert to the last working version first, investigate second.
5. **Network safety**: anything internal goes over the tailnet only.
