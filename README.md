# LoliKingdom Homelab

> Proxmox VE 9.1 home server — LXC containers, local LLM inference, media server, workflow automation.

## Architecture

```
┌───────────────────────────────────────────────────────┐
│              Proxmox VE 9.1 — LoliKingdom               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│  │ CasaOS   │ │ Botsito  │ │ Ollama   │ │ OpenWebUI│  │
│  │ LXC      │ │ VM (Win) │ │ LXC      │ │ LXC      │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │ Jellyfin │ │ n8n      │ │ Minecraft│                │
│  │ LXC      │ │ LXC      │ │ Server   │                │
│  └──────────┘ └──────────┘ └──────────┘                │
│                                                        │
│  GPU Passthrough: NVIDIA GTX 1660 Super                 │
│  Storage:   LVM (Personal) 1.8TB + LVM (Server) 1.8TB  │
└───────────────────────────────────────────────────────┘
```

## Hardware Specs

| Component | Detail |
|---|---|
| **Motherboard** | Gigabyte B550M AORUS ELITE |
| **CPU** | AMD Ryzen 5 3600 (6C/12T) @ 4.2 GHz |
| **RAM** | 32 GB DDR4 (4x8GB @ 3200 MT/s) |
| **GPU** | NVIDIA GeForce GTX 1660 SUPER (6GB) — vfio-pci passthrough |
| **OS Drive** | WD Green 480GB SSD (Proxmox VE) |
| **Storage 1** | Seagate 2TB HDD (Personal VM — Botsito) |
| **Storage 2** | WD 2TB HDD (CasaOS LXC) |
| **Network** | Realtek RTL8111 Gigabit Ethernet — bridge vmbr0 |

## Services

| Service | Type | Purpose | Resources |
|---|---|---|---|
| **CasaOS** | LXC (ID 102) | Home server OS — Docker, NAS, apps | 16GB RAM, 950GB disk |
| **Botsito** | VM (ID 104) | Windows 11 with GPU passthrough | 9GB RAM, 320GB disk |
| **Ollama** | LXC | Local LLM inference (GPU accelerated) | Via CasaOS |
| **OpenWebUI** | LXC | Chat interface for LLMs | Via CasaOS |
| **n8n** | LXC | Workflow automation | Via CasaOS |
| **Jellyfin** | LXC | Media server | Via CasaOS |
| **Minecraft Server** | LXC | 24/7 Cobbleverse server (playit.gg tunnel) | Via CasaOS |

## GPU Passthrough

NVIDIA GTX 1660 Super (vfio-pci) passed through to Ollama for local LLM inference.

- Kernel driver: `vfio-pci` (dedicated GPU, not shared with host)
- **Models:** Llama 3, Mistral, and other 7B-13B parameter models
- **Integration:** Connected to VSCode and PyCharm for AI-assisted coding
- **Performance:** Optimized for local inference without cloud dependency

## Host OS

- **OS:** Debian GNU/Linux 13 (trixie)
- **Kernel:** 6.17.9-1-pve (Proxmox VE optimized)
- **Proxmox:** pve-manager 9.1.5

## Why This Matters

This homelab demonstrates hands-on experience with:
- Linux system administration (Debian)
- Containerization (LXC/LXD)
- Virtualization (Proxmox VE, KVM/QEMU)
- GPU passthrough configuration (vfio-pci)
- Self-hosted AI infrastructure (Ollama, OpenWebUI)
- Network configuration (bridges, VLANs, tunnels)
- Workflow automation (n8n)
- Media server management (Jellyfin, NAS)
- LVM storage management
- Remote access (playit.gg tunnel)

---

*Built and maintained as part of my portfolio for remote infrastructure/DevOps roles.*
