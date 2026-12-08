## 👋🏾 Hey, I'm rey... 

### 🔧 Journeyman Pipefitter | Welder | 3rd-Year Plumber → Cybersecurity Professional · CompTIA Security+ Certified

![CompTIA Security+ Certified](https://img.shields.io/badge/CompTIA%20Security%2B-Certified%20%C2%B7%20December%202026-C00000)

I spent 11+ years in industrial shutdowns, maintenance, and new construction. Now I'm pivoting into cybersecurity with hands-on infrastructure and security engineering.

---

## 🧪 Homelab & Projects

### 🔐 Immutable Container Host (Fedora CoreOS + Podman + Quadlets)
- Built a production-grade media automation stack on an immutable, container-optimized OS
- **Rootless Podman** with Quadlets — zero Docker daemon, zero root exposure
- **SELinux** enforcing mode for container isolation and mandatory access control
- **Tailscale WireGuard VPN** with SSO — zero ports exposed to the internet
- **3-2-1 backup strategy**: Proxmox daily snapshots → external drive, Duplicati → Backblaze B2, GitHub → IaC
- **Podman health checks** + ntfy.sh push notifications for real-time failure alerts
- **Version pinning** to prevent supply-chain attacks via unpinned container updates
- Full rebuild from bare metal to operational in **under 15 minutes** with Butane/Ignition

### 🐧 Container Migration & Platform Evaluation
- Migrated Docker Compose stack from Ubuntu Server to Fedora Server + Podman
- Evaluated security tradeoffs: daemonized vs. daemonless, root vs. rootless containers
- Wrapped entire stack in a single systemd service for lifecycle management

### 🎬 Media Automation Stack (Ubuntu + Docker → Fedora CoreOS)
- Sonarr, Radarr, Prowlarr, Bazarr, SABnzbd, Jellyfin, Jellyseerr, Maintainerr, Duplicati
- Automated quality profiles preferring x265 & AV1 for space efficiency
- Smart media cleanup with Maintainerr (watched → delete, favorites/collections → keep)
- GPU passthrough evaluation (AMD 4600G APU) — documented limitations for iGPU virtualization

## 🏗️ Homelab Journey

| Stage | Stack | What I Learned |
|-------|-------|----------------|
| 1. 🐧 | Ubuntu + Docker Compose | Containerization basics, networking, persistent storage, service orchestration |
| 2. 🏗️ | Fedora CoreOS + Podman Quadlets | Immutable infrastructure, rootless containers, SELinux, daemonless architecture, IaC with Butane/Ignition |
| 3. 🤖 | Ansible + Proxmox API | Zero-touch provisioning, secrets management with vault, idempotent configuration, full rebuild from one command |

---

## 🛠 Tech Stack

[![Tech Stack](https://skillicons.dev/icons?i=ubuntu,linux,bash,docker,kubernetes,ansible,git,github,go,ts,py,cloudflare,prometheus,grafana&perline=7)](https://skillicons.dev)

---

## 🤖 Infrastructure as Code

Rebuilt my entire 10-container CoreOS homelab into a single Ansible playbook:

```bash
ansible-playbook ~/homelab-ansible/playbooks/provision-homelab.yml --ask-vault-pass
```

- Zero-touch deployment: From bare CoreOS to fully operational in ~15 minutes

- Secrets management: All API keys, passwords, and tokens encrypted with ansible-vault

- Idempotent: Run it once or a hundred times — same result, no breakage

- Git-backed: Playbook lives on GitHub, not on any single machine

Stack automated: Sonarr, Radarr, Prowlarr, Bazarr, SABnzbd, Jellyfin, Jellyseerr, Duplicati, Maintainerr, plus monitoring (ntfy.sh) and auto-updates.

---

## 🔍 What I'm Learning

- Infrastructure-as-Code (Butane/Ignition)
- SELinux policy management
- Zero-trust networking (WireGuard/Tailscale)
- Container security hardening
- Supply-chain risk mitigation
- Security+ (certified, December 2026)
- CCNA (up next)

---

## 📫 Let's Connect

- 📧 rey4one6@icloud.com

- 🐙 [github.com/rey4one6](https://github.com/rey4one6)

---

*"From pipefitting to packet filtering — same troubleshooting mindset, different tools."*
