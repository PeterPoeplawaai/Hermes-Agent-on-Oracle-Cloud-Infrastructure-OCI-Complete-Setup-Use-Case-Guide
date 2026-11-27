# Hermes Agent on Oracle Cloud Infrastructure (OCI) — Complete Setup & Use Case Guide

This guide covers deploying **Hermes Agent** and its **Web Dashboard** on an Oracle Cloud Infrastructure (OCI) Ubuntu 24.04 ARM64 (`VM.Standard.A1.Flex`) instance (`wireguard-pihole`), locking down all HTTP listeners so **only your WireGuard / AmneziaWG VPN clients (`10.0.0.0/24`) can access them**, and configuring high-value automated workflows.

![Secure Hermes Agent Architecture](Secure-Hermes-Agent-Architecture.png)

---

## Table of Contents

1. [Architecture & Security Overview](#1-architecture--security-overview)
2. [Prerequisites & Host Verification](#2-prerequisites--host-verification)
3. [Option A: Native Installation with Dedicated User & systemd (Recommended)](#3-option-a-native-installation-with-dedicated-user--systemd-recommended)
   - [3.1 Create an Isolated System User](#31-create-an-isolated-system-user)
   - [3.2 Install Hermes Agent](#32-install-hermes-agent)
   - [3.3 Run Initial Setup & Doctor Checks](#33-run-initial-setup--doctor-checks)
   - [3.4 Bind Gateway API & Dashboard to Your VPN IP (`10.0.0.10`)](#34-bind-gateway-api--dashboard-to-your-vpn-ip-100010)
   - [3.5 Configure Persistent `systemd` Services](#35-configure-persistent-systemd-services)
4. [Option B: Docker Compose Deployment](#4-option-b-docker-compose-deployment)
   - [4.1 Seed Persistent Configuration](#41-seed-persistent-configuration)
   - [4.2 Deploy with VPN-Only Port Mapping](#42-deploy-with-vpn-only-port-mapping)
5. [Firewall, DNS & OCI Network Hardening](#5-firewall-dns--oci-network-hardening)
   - [5.1 Host Firewall (`nftables` / `ufw`) Rules](#51-host-firewall-nftables--ufw-rules)
   - [5.2 OCI Virtual Cloud Network (VCN) Verification](#52-oci-virtual-cloud-network-vcn-verification)
   - [5.3 Optional: Internal Pi-hole Local DNS Record](#53-optional-internal-pi-hole-local-dns-record)
6. [Verification & Day-2 Operations](#6-verification--day-2-operations)
7. [Practical Use Cases & Configuration Recipes](#7-practical-use-cases--configuration-recipes)
   - [7.1 Morning Infrastructure & Security Briefing (Cron)](#71-morning-infrastructure--security-briefing-cron)
   - [7.2 Approval-Gated Update & Patch Assistant](#72-approval-gated-update--patch-assistant)
   - [7.3 Delta-Only Technical & CVE Research Watchdog](#73-delta-only-technical--cve-research-watchdog)
   - [7.4 Self-Improving Operational Runbooks (Custom Skill)](#74-self-improving-operational-runbooks-custom-skill)

---

## 1. Architecture & Security Overview

On a multi-purpose OCI node hosting WireGuard/AmneziaWG, Pi-hole, Netdata, and automation tooling, Hermes Agent should operate strictly inside your private overlay network:

```text
[Remote Laptop / Phone]
        │
        ▼  (Encrypted WireGuard / AmneziaWG Tunnel: 10.0.0.0/24)
┌───────────────────────────────────────────────────────────────────┐
│  OCI VM: wireguard-pihole (Ubuntu 24.04 ARM64)                    │
│                                                                   │
│  Public NIC (ens3):  SSH (:2525), VPN UDP Ports ONLY              │
│                      Ports 9119 & 8642 BLOCKED / UNBOUND          │
│                                                                   │
│  VPN Interface (wg0 / awg0 -> 10.0.0.10):                         │
│   ├── Hermes Web Dashboard  ──► 10.0.0.10:9119 (Auth Required)    │
│   └── Hermes Gateway API    ──► 10.0.0.10:8642 (Bearer Token)     │
│                                                                   │
│  Isolated Runtime: user `hermes` (/opt/hermes/.hermes)            │
└───────────────────────────────────────────────────────────────────┘
```

* **Zero Public HTTP Exposure:** Both the Web Dashboard (`9119`) and Gateway API (`8642`) bind exclusively to your VPN interface IP (`10.0.0.10`).
* **Defense in Depth:** Even if a socket were misconfigured, host firewall rules (`nftables`/`ufw`) and OCI Security Lists drop external traffic to `9119` and `8642`.
* **Authentication Gate:** Hermes enforces authentication automatically whenever the Web Dashboard is bound to a non-loopback address.

---

## 2. Prerequisites & Host Verification

Connect to your OCI instance over SSH (`ssh -p 2525 ubuntu@<your-server-ip>`) and confirm your environment before installing:

1. **Confirm your VPN interface IP (`10.0.0.10`):**
   ```bash
   ip -4 addr show wg0 || ip -4 addr show awg0
   ```
   *(If your VPN interface uses a different address, substitute that IP for `10.0.0.10` throughout this guide.)*

2. **Verify available disk space (Hermes requires ~3–5 GB for its Python runtime, dependencies, and skills):**
   ```bash
   df -h / /opt
   ```

3. **Install required base system utilities:**
   ```bash
   sudo apt update && sudo apt install -y git curl ca-certificates xz-utils tar
   ```

---

## 3. Option A: Native Installation with Dedicated User & `systemd` (Recommended)

Running Hermes natively under a dedicated system account gives it clean process isolation while allowing direct, controllable access to CLI tools you explicitly authorize.

### 3.1 Create an Isolated System User

Create the `hermes` service user and enable `systemd` user lingering so background services survive logouts and reboots:

```bash
sudo adduser --system --group --shell /bin/bash --home /opt/hermes hermes
sudo loginctl enable-linger hermes
```

### 3.2 Install Hermes Agent

Switch into the `hermes` user shell and run the official installer:

```bash
sudo -iu hermes
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc
```

Verify that the `hermes` binary is available on `PATH`:

```bash
command -v hermes
hermes --version
```

> **Tip:** If `command -v hermes` returns nothing in a non-login shell, ensure `~/.local/bin` is exported in `/opt/hermes/.bashrc`:
> ```bash
> echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
> ```

### 3.3 Run Initial Setup & Doctor Checks

Still logged in as `hermes`, launch the interactive configuration wizard to connect your LLM provider (OpenRouter, Anthropic, OpenAI-compatible endpoint, or local Ollama) and enable initial toolsets:

```bash
hermes setup
hermes doctor
```

Fix any missing dependency warnings flagged by `hermes doctor` before starting background services.

### 3.4 Bind Gateway API & Dashboard to Your VPN IP (`10.0.0.10`)

#### 1. Configure the Gateway API Server (`~/.hermes/.env`)
Edit `/opt/hermes/.hermes/.env` to bind the OpenAI-compatible API server strictly to `10.0.0.10`:

```bash
cat >> ~/.hermes/.env <<'EOF'

# VPN-Only Gateway API Binding
API_SERVER_ENABLED=true
API_SERVER_HOST=10.0.0.10
API_SERVER_PORT=8642
API_SERVER_KEY=REPLACE_WITH_LONG_RANDOM_TOKEN
EOF
```

Generate a strong token for `API_SERVER_KEY` using `openssl rand -hex 32`.

#### 2. Configure Web Dashboard Authentication
Because `10.0.0.10` is a non-loopback address, Hermes requires authentication credentials before starting the Web Dashboard. Add these variables to `/opt/hermes/.hermes/.env`:

```bash
cat >> ~/.hermes/.env <<'EOF'

# Web Dashboard Authentication (Required for VPN Binding)
HERMES_DASHBOARD_BASIC_AUTH_USERNAME=admin
HERMES_DASHBOARD_BASIC_AUTH_PASSWORD=REPLACE_WITH_STRONG_PASSWORD
HERMES_DASHBOARD_BASIC_AUTH_SECRET=REPLACE_WITH_64_CHAR_RANDOM_SECRET
EOF
```

#### 3. Restrict Messaging Adapters (If Used)
If you connect Telegram, Discord, or Slack via `hermes gateway setup`, always configure `ALLOWED_USERS` / user ID allowlists in `~/.hermes/.env` so only your personal account IDs can issue commands.

### 3.5 Configure Persistent `systemd` Services

Exit back to your `sudo`-capable admin user (`exit`) and create two system-level `systemd` units that wait for the network and bind cleanly to `10.0.0.10`.

#### 1. Hermes Gateway Service (`/etc/systemd/system/hermes-gateway.service`)
```bash
sudo tee /etc/systemd/system/hermes-gateway.service > /dev/null <<'EOF'
[Unit]
Description=Hermes Agent Gateway & Cron Scheduler
After=network-online.target wg-quick@wg0.service
Wants=network-online.target

[Service]
Type=simple
User=hermes
Group=hermes
WorkingDirectory=/opt/hermes
Environment="HOME=/opt/hermes"
Environment="PATH=/opt/hermes/.local/bin:/usr/local/bin:/usr/bin:/bin"
EnvironmentFile=/opt/hermes/.hermes/.env
ExecStart=/opt/hermes/.local/bin/hermes gateway run
Restart=always
RestartSec=5

# Basic Hardening
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
```

#### 2. Hermes Web Dashboard Service (`/etc/systemd/system/hermes-dashboard.service`)
```bash
sudo tee /etc/systemd/system/hermes-dashboard.service > /dev/null <<'EOF'
[Unit]
Description=Hermes Agent Web Dashboard (VPN-Only)
After=network-online.target wg-quick@wg0.service hermes-gateway.service
Wants=network-online.target

[Service]
Type=simple
User=hermes
Group=hermes
WorkingDirectory=/opt/hermes
Environment="HOME=/opt/hermes"
Environment="PATH=/opt/hermes/.local/bin:/usr/local/bin:/usr/bin:/bin"
EnvironmentFile=/opt/hermes/.hermes/.env
ExecStart=/opt/hermes/.local/bin/hermes dashboard --host 10.0.0.10 --port 9119 --no-open
Restart=always
RestartSec=5

# Basic Hardening
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
```

*(Note: If your VPN service is named `awg-quick@awg0.service`, update the `After=` line accordingly.)*

Enable and start both services:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hermes-gateway.service hermes-dashboard.service
sudo systemctl status hermes-gateway.service hermes-dashboard.service
```

---

## 4. Option B: Docker Compose Deployment

If you prefer running Hermes inside a container alongside your existing Docker workloads, use the official multi-arch image (`nousresearch/hermes-agent:latest`), which supports `linux/arm64`.

### 4.1 Seed Persistent Configuration

Create a dedicated host directory for Hermes state (`/opt/hermes-data`) and run the interactive setup container once:

```bash
sudo mkdir -p /opt/hermes-data
sudo chown -R $USER:$USER /opt/hermes-data

docker run -it --rm \
  -e HERMES_UID=$(id -u) \
  -e HERMES_GID=$(id -g) \
  -v /opt/hermes-data:/opt/data \
  nousresearch/hermes-agent:latest setup
```

### 4.2 Deploy with VPN-Only Port Mapping

Create `/opt/hermes-docker/docker-compose.yml` and map ports **explicitly to `10.0.0.10`**:

```yaml
services:
  hermes:
    image: nousresearch/hermes-agent:latest
    container_name: hermes-agent
    restart: unless-stopped
    command: gateway run
    volumes:
      - /opt/hermes-data:/opt/data
    ports:
      - "10.0.0.10:8642:8642"
      - "10.0.0.10:9119:9119"
    environment:
      - HERMES_UID=${HERMES_UID:-1000}
      - HERMES_GID=${HERMES_GID:-1000}
      - API_SERVER_ENABLED=true
      - API_SERVER_HOST=0.0.0.0
      - API_SERVER_PORT=8642
      - API_SERVER_KEY=REPLACE_WITH_LONG_RANDOM_TOKEN
      - HERMES_DASHBOARD=1
      - HERMES_DASHBOARD_HOST=0.0.0.0
      - HERMES_DASHBOARD_PORT=9119
      - HERMES_DASHBOARD_BASIC_AUTH_USERNAME=admin
      - HERMES_DASHBOARD_BASIC_AUTH_PASSWORD=REPLACE_WITH_STRONG_PASSWORD
      - HERMES_DASHBOARD_BASIC_AUTH_SECRET=REPLACE_WITH_64_CHAR_RANDOM_SECRET
    deploy:
      resources:
        limits:
          memory: 4G
          cpus: "2.0"
```

> **Why `0.0.0.0` inside the container?** Inside Docker's bridge network namespace, the container must listen on `0.0.0.0` so Docker's userland proxy can forward traffic, while Docker's host port binding (`10.0.0.10:9119:9119`) ensures the host OS only opens the socket on your VPN IP (`10.0.0.10`).

Launch the container:

```bash
cd /opt/hermes-docker
docker compose up -d
docker compose logs -f
```

---

## 5. Firewall, DNS & OCI Network Hardening

### 5.1 Host Firewall (`nftables` / `ufw`) Rules

Ensure your host firewall allows `9119` and `8642` **only** from your VPN subnet (`10.0.0.0/24`) on your VPN interface (`wg0` or `awg0`):

* **If using `ufw`:**
  ```bash
  sudo ufw allow in on wg0 from 10.0.0.0/24 to 10.0.0.10 port 9119 proto tcp comment 'Hermes Dashboard VPN'
  sudo ufw allow in on wg0 from 10.0.0.0/24 to 10.0.0.10 port 8642 proto tcp comment 'Hermes API VPN'
  sudo ufw reload
  ```

* **If using `nftables`:**
  Add rules inside your `input` chain accepting `iifname { "wg0", "awg0" } ip saddr 10.0.0.0/24 tcp dport { 8642, 9119 } accept`, while keeping your default `input` policy set to `drop`.

### 5.2 OCI Virtual Cloud Network (VCN) Verification

In the **Oracle Cloud Console** under **Networking → Virtual Cloud Networks → Security Lists (or NSGs)**:
* Confirm **no** ingress rules exist for TCP ports `9119` or `8642`.
* Only your hardened SSH port (`2525`) and WireGuard/AmneziaWG UDP ports should appear in public ingress rules.

### 5.3 Optional: Internal Pi-hole Local DNS Record

Since you run **Pi-hole** on `10.0.0.10`, you can give the dashboard a clean internal hostname (such as `hermes.vpn` or `hermes.home.arpa`) so you don't have to memorize IP addresses:

1. Open Pi-hole Admin (`http://10.0.0.10/admin`) → **Local DNS → DNS Records**.
2. Add Domain: `hermes.vpn` → IP Address: `10.0.0.10`.
3. Access the dashboard from any VPN client at `http://hermes.vpn:9119`.

*(Remember: Hermes checks the HTTP `Host` header against its bound host/allowed hosts. If you access it via `hermes.vpn`, ensure `hermes.vpn` is permitted or connect directly via `http://10.0.0.10:9119`.)*

---

## 6. Verification & Day-2 Operations

Run these checks to confirm your deployment is both reachable over VPN and invisible from the public internet:

1. **Verify Socket Bindings on the Server:**
   ```bash
   ss -tulpn | grep -E '8642|9119'
   ```
   Expected output must show `10.0.0.10:9119` and `10.0.0.10:8642`—**never** `0.0.0.0` or `*`.

2. **Test from a Connected VPN Client:**
   ```bash
   # Check Gateway API health
   curl -s http://10.0.0.10:8642/health

   # Check Authenticated Models endpoint
   curl -s -H "Authorization: Bearer YOUR_API_SERVER_KEY" http://10.0.0.10:8642/v1/models
   ```
   Open `http://10.0.0.10:9119` in your browser and sign in with your configured dashboard credentials.

3. **Test from Outside the VPN (Disconnect VPN First):**
   ```bash
   curl -m 5 http://<YOUR_PUBLIC_OCI_IP>:9119
   ```
   This request must time out or immediately refuse connection.

4. **Routine Upgrades:**
   * **Native install:**
     ```bash
     sudo -iu hermes -c "hermes update && hermes doctor"
     sudo systemctl restart hermes-gateway hermes-dashboard
     ```
   * **Docker install:**
     ```bash
     cd /opt/hermes-docker && docker compose pull && docker compose up -d
     ```

---

## 7. Practical Use Cases & Configuration Recipes

Once Hermes is running persistently on your OCI host, you can use its **built-in cron scheduler**, **persistent memory**, and **skills system** to automate daily infrastructure and research work.

---

### 7.1 Morning Infrastructure & Security Briefing (Cron)

**What it does:** Every morning at `07:30`, Hermes inspects disk usage, memory pressure, failed `systemd` units, Docker container health, SSH login anomalies, and TLS certificate expiration dates, then saves a clean Markdown briefing (and optionally sends a digest to your chat channel). Because Hermes retains persistent memory, it learns your baseline and highlights genuine changes rather than static noise.

#### Step 1: Create a Read-Only Audit Skill
Create `/opt/hermes/.hermes/skills/ops-briefing/SKILL.md`:

```bash
sudo -iu hermes
mkdir -p ~/.hermes/skills/ops-briefing
cat > ~/.hermes/skills/ops-briefing/SKILL.md <<'EOF'
---
name: ops-briefing
description: Daily read-only server health, container status, and security anomaly check
---

# Daily Infrastructure & Security Briefing

When asked to run the daily ops briefing:
1. Run read-only system checks:
   - Disk & inode usage (`df -h`, `df -i`)
   - Memory & load average (`free -h`, `uptime`)
   - Failed systemd units (`systemctl --failed --no-pager`)
   - Docker container states & restart counts (`docker ps -a --format "table {{.Names}}\t{{.Status}}"`)
   - Recent SSH auth failures in the last 24h (`journalctl -u ssh --since "24 hours ago" | grep -i "failed\|invalid" | tail -n 20`)
2. Compare findings against your persistent memory of previous briefings.
3. Produce a concise Markdown report saved to `~/briefings/YYYY-MM-DD.md` with three sections:
   - **Action Required** (items needing immediate attention)
   - **Notable Changes** (deltas since yesterday)
   - **Healthy Baseline** (1-line summary of normal subsystems)
EOF
```

#### Step 2: Schedule the Daily Cron Job
Launch the Hermes CLI (`hermes`) and instruct it to register the recurring schedule:

```text
Create a daily cron job at 07:30 Europe/Berlin time that runs the `ops-briefing` skill and writes today's report to ~/briefings/.
```

Verify active schedules anytime with:
```bash
hermes cron list
```

---

### 7.2 Approval-Gated Update & Patch Assistant

**What it does:** Periodically checks for pending Ubuntu security updates and newer Docker image tags for your self-hosted stack, verifies that recent backups exist, drafts an upgrade plan, and **waits for your explicit approval** before executing any mutating command.

#### Step 1: Enforce Approval Gates in Config
In `/opt/hermes/.hermes/config.yaml`, ensure dangerous/mutating terminal commands require explicit user confirmation rather than auto-approving:

```yaml
terminal:
  require_approval: true
  timeout: 120
```

#### Step 2: Create the Patch Watchdog Skill
Create `/opt/hermes/.hermes/skills/patch-watchdog/SKILL.md`:

```bash
mkdir -p ~/.hermes/skills/patch-watchdog
cat > ~/.hermes/skills/patch-watchdog/SKILL.md <<'EOF'
---
name: patch-watchdog
description: Check pending OS security patches and container image updates without applying them automatically
---

# Patch & Update Watchdog

1. Check pending APT security upgrades in simulation mode (`apt-get -s upgrade | grep ^Inst`).
2. List running Docker images and check whether newer digests exist upstream without pulling or restarting containers.
3. Verify the timestamp of the most recent backup archive before proposing any change.
4. Summarize available updates, potential breaking changes, and exact rollback steps.
5. **NEVER** run `apt upgrade`, `docker compose up`, or service restarts until the user explicitly replies with approval.
EOF
```

#### Step 3: Schedule Twice-Weekly Checks
In `hermes`, schedule it for Monday and Thursday mornings:

```text
Schedule a cron job every Monday and Thursday at 08:00 to run the `patch-watchdog` skill and alert me if security updates or container updates are waiting.
```

---

### 7.3 Delta-Only Technical & CVE Research Watchdog

**What it does:** Tracks specific GitHub repositories, WireGuard/Linux kernel advisories, or AI tooling releases on a schedule. Unlike generic news digests, Hermes compares new findings against past runs in its memory and outputs **only net-new developments**, separating verified release notes from unconfirmed chatter.

#### Configuration
Ask Hermes directly in a session or via the Web Dashboard:

```text
Set up a weekly research cron job every Friday at 16:00 that checks recent releases and security advisories for:
1. NousResearch/hermes-agent
2. WireGuard / AmneziaWG
3. Pi-hole core and FTL

Compare what you find against previous runs in memory. Report ONLY new releases, breaking config changes, or security fixes since last week. Format as a clean Markdown table with links and an "Action Needed on My Server?" column.
```

---

### 7.4 Self-Improving Operational Runbooks (Custom Skill)

**What it does:** Turns every manual troubleshooting session on your OCI instance into permanent documentation. Whenever you debug a networking quirk, update firewall rules, or tune a service with Hermes, you instruct it to sanitize secrets and update your local runbook repository.

#### Step 1: Create the Runbook Maintainer Skill
```bash
mkdir -p ~/.hermes/skills/runbook-scribe
cat > ~/.hermes/skills/runbook-scribe/SKILL.md <<'EOF'
---
name: runbook-scribe
description: Distill troubleshooting sessions into sanitized Markdown runbooks
---

# Operational Runbook Scribe

When asked to document a session or infrastructure change:
1. Extract the root cause, exact diagnostic commands, and final working configuration.
2. **Sanitize all sensitive data:** replace API keys, passwords, tokens, and public IP addresses with descriptive placeholders (e.g., `<REDACTED_TOKEN>`, `<PUBLIC_IP>`). Keep private RFC1918 VPN IPs (`10.0.0.x`) intact for clarity.
3. Write or update a structured Markdown runbook in `~/runbooks/<topic>.md` containing:
   - **Symptom / Goal**
   - **Root Cause**
   - **Step-by-Step Resolution**
   - **Verification Command**
   - **Rollback Procedure**
EOF
```

#### Step 2: Invoke After Any Change
At the end of any maintenance session in the dashboard or CLI, simply say:

```text
Use the `runbook-scribe` skill to document the WireGuard and Hermes firewall rules we just verified into ~/runbooks/hermes-vpn-hardening.md.
```
