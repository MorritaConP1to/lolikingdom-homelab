# LoliKingdom Homelab

> Proxmox VE 9.1 home server — LXC containers, local LLM inference, media server, workflow automation.

## Architecture

```
┌──────────────────────────────────────────────────┐
│              Proxmox VE 9.1 Host                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │ Ollama   │ │OpenWebUI │ │ n8n      │           │
│  │ LXC      │ │ LXC      │ │ LXC      │           │
│  └──────────┘ └──────────┘ └──────────┘           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │ Jellyfin │ │ NAS      │ │ Minecraft│           │
│  │ LXC      │ │ LXC      │ │ Server   │           │
│  └──────────┘ └──────────┘ └──────────┘           │
│                                                   │
│  GPU Passthrough: NVIDIA GTX 1660 Super            │
└──────────────────────────────────────────────────┘
```

## Services

| Service | Purpose | Access |
|---|---|---|
| **Proxmox VE** | Virtualization platform | Web UI |
| **Ollama** | Local LLM inference | API + CLI |
| **OpenWebUI** | Chat interface for LLMs | Web UI |
| **n8n** | Workflow automation | Web UI |
| **Jellyfin** | Media server | Web UI |
| **NAS** | File and photo storage | Network share |
| **Minecraft Server** | 24/7 game server (Cobbleverse) | playit.gg tunnel |

## GPU Passthrough

NVIDIA GTX 1660 Super passed through to Ollama LXC for local LLM inference.

- **Models:** Llama 3, Mistral, and other open-weight models
- **Integration:** Connected to VSCode and PyCharm for AI-assisted coding
- **Performance:** Optimized for 7B-13B parameter models

## Hardware

- Custom-built PC
- CPU: [Model] — [RAM] GB RAM
- GPU: NVIDIA GTX 1660 Super (6GB)
- Storage: SSD (OS) + HDD (NAS data)
- Network: Gigabit LAN

## Why This Matters

This homelab demonstrates hands-on experience with:
- Linux system administration (Debian-based)
- Containerization (LXC)
- Virtualization (Proxmox VE)
- GPU passthrough configuration
- Self-hosted AI infrastructure
- Network configuration and remote access
- Workflow automation

---

*Part of my portfolio for remote infrastructure roles.*
