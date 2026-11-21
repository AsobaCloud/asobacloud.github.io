---
title: "Deploy"
layout: default
nav_order: 1
parent: "Edge Deployment"
---

# Deploy the Edge Stack

This guide deploys the full Ona Platform stack on Ubuntu 22.04 — real-time monitoring, LSTM/TCN forecasting, JEPA anomaly detection, and automated maintenance workflows. No cloud account required.

The supported **customer** path is a licensed, offline edge bundle downloaded from the [Ona Edge License Portal](https://license.asoba.co). It does **not** require cloning the private `platform` repository, building from source, logging in to a container registry, or internet access on the target host after the bundle has been transferred.

An Ona Edge license gives you access to download the installable bundle from the license portal. Sign in at https://license.asoba.co with the credentials from your license activation email, confirm your licensed release tag, and download the matching `ona-edge-<tag>.tar.gz`.

---

## Hardware Requirements

| Component | Minimum | Recommended | Notes |
|---|---|---|---|
| **CPU** | 4 cores | 8+ cores | Training and inference are CPU-bound without a GPU |
| **RAM** | 8 GB | 16 GB | 8 GB supports inference only; 16 GB supports full stack + training |
| **Disk** | 20 GB free | 50+ GB | Docker images (~5 GB), PostgreSQL data, and ML artifacts grow over time |
| **GPU** | None | NVIDIA 4+ GB VRAM | Optional — enables GPU-accelerated LSTM training and TensorFlow inference |
| **Network** | LAN access | LAN + WAN | WAN needed for remote SSH and Huawei FusionSolar API |

### RAM tiers

| RAM | Forecasting Inference | Site-Specific Training | Full Stack + Training |
|---|---|---|---|
| 8 GB | ✅ (stop non-essential services first) | ❌ | ❌ |
| 12 GB | ✅ | ✅ (stop heavy services during training) | ❌ |
| 16 GB | ✅ | ✅ | ✅ |
| 24 GB+ | ✅ | ✅ | ✅ (with headroom) |

---

## Preflight Check

Run these before starting to verify the system meets requirements:

```bash
nproc                                                    # CPU cores (need ≥ 4)
free -m | awk '/^Mem:/{print $2}'                        # RAM in MB (need ≥ 8000)
df -h / | awk 'NR==2{print $4}'                          # Free disk (need ≥ 20G)
nvidia-smi --query-gpu=name,memory.total --format=csv,noheader 2>/dev/null \
  || echo "No NVIDIA GPU (CPU-only mode)"
docker --version
python3 --version
```

Minimum: 4 CPU cores, 8 GB RAM, 20 GB free disk, Docker installed, Python 3.8+.

---

## Prerequisites

### Docker Engine

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable docker && sudo systemctl start docker
sudo usermod -aG docker $USER
# Log out and back in for the group change to take effect
```

### Python dependencies

```bash
sudo apt install -y python3 python3-pip
pip3 install psycopg bcrypt
```

### License credentials

Sign in at https://license.asoba.co with the credentials from your license activation email to access your download. If you have not received an activation email, contact **support@asoba.co**. Do not use `git clone`, `docker compose build`, or registry logins as the customer install path.

### API Keys

| Key | Required For | How to Obtain |
|---|---|---|
| `VISUAL_CROSSING_API_KEY` | Weather data for forecasting | [Visual Crossing](https://www.visualcrossing.com/) — free tier available |
| `HUAWEI_USERNAME` | Huawei FusionSolar inverter data | Huawei FusionSolar admin account |
| `HUAWEI_SYSTEM_CODE` | Huawei FusionSolar API auth | Huawei Northbound API key |

Add to `~/.bashrc` for persistence across reboots:

```bash
echo 'export VISUAL_CROSSING_API_KEY="<your-key>"' >> ~/.bashrc
echo 'export HUAWEI_USERNAME="<your-username>"' >> ~/.bashrc
echo 'export HUAWEI_SYSTEM_CODE="<your-code>"' >> ~/.bashrc
source ~/.bashrc
```

The platform starts without Huawei credentials if you are not collecting from Huawei inverters. The Visual Crossing key is required for weather-dependent forecasting.

---

## Obtain And Verify The Bundle

Download the archive and record its release tag, filename, and SHA-256 from the [license portal](https://license.asoba.co). Transfer the archive to the Ubuntu edge host. For a disconnected host, provision Docker, the Compose plugin, Python, `bcrypt`, and `psycopg` before disconnecting, or supply those packages through your offline package source.

On the edge host, open Bash in the download directory. The following block prompts for the values from the portal and checks the transferred archive.

```bash
read -r -p "Licensed release tag: " EDGE_TAG
read -r -p "Downloaded archive filename: " EDGE_ARCHIVE
read -r -p "Portal SHA-256: " EDGE_SHA256
printf "%s  %s\n" "$EDGE_SHA256" "$EDGE_ARCHIVE" | sha256sum -c -
```

Expect the archive filename followed by `OK`. If verification fails, stop and repeat the download or transfer before proceeding.

---

## Installation

In the same Bash session on the Ubuntu edge host, extract the verified archive, load its images, and start the stack. Use an account with Docker access and sudo privileges for host setup.

```bash
export ONA_EDGE_TAG="$EDGE_TAG"
EDGE_BUNDLE="$PWD/ona-edge-$ONA_EDGE_TAG"
printf "%s  %s\n" "$EDGE_SHA256" "$EDGE_ARCHIVE" | sha256sum -c - &&
  tar -xzf "$EDGE_ARCHIVE" &&
  bash "$EDGE_BUNDLE/scripts/local/load_edge_bundle.sh" "$EDGE_BUNDLE" &&
  bash "$EDGE_BUNDLE/scripts/local/install_edge.sh" "$EDGE_BUNDLE"
```

Expect the installer to report completion. Keep the extracted directory because the running stack uses files from it. If an image is missing, verify that your tag matches the archive, then repeat the bundled load and install steps.

The bundle loader verifies `SHA256SUMS` and runs `docker load -i images.tar`. The installer uses only `docker-compose.edge.yml`, starts PostgreSQL and Redis, initializes the databases, seeds `admin` / `admin`, brings up the microservices, and deploys Nginx and the web UI.

The installer performs these steps:

| Step | Action |
|---|---|
| 1 | Check Docker and host Python dependencies |
| 2 | Start PostgreSQL and Redis |
| 3 | Initialize databases (`ona_telemetry`, `ona_auth`, `ona_control`, `pvinsight`) |
| 4 | Seed auth (`admin`/`admin`) and control-plane baseline data |
| 5 | Start the default Compose services |
| 6 | Deploy Nginx edge proxy and web UI |
| 7 | Attempt to install Platform Health on port 3000 |
| 8 | Prepare the notebook workspace and offer opt-in instructions |

Either answer to the notebook prompt leaves jobs stopped. See [Notebook Service](./notebooks) to set up JupyterLab or run a managed job.

---

## Post-Install Verification

On the Ubuntu edge host, run these local checks in Bash. Expect a JWT from the login, a JSON health response from Forecasting, and a JSON status response if Platform Health was installed. If a check fails, use the troubleshooting steps below.

```bash
# Auth — should return a JWT
curl -s -X POST http://localhost/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"admin"}' | python3 -m json.tool

# Forecasting API health
curl -s http://localhost:8002/health | python3 -m json.tool

# Platform Health dashboard status
curl -s http://localhost:3000/api/status | python3 -m json.tool
```

### Change the default password immediately

The stack is seeded with `admin` / `admin` for first-run convenience only. Change this password before connecting the device to any network beyond local development.

---

## Accessing the Platform

### Local (on the device)

| URL | Description |
|---|---|
| `http://localhost/` | Platform web UI |
| `http://localhost/api/auth/login` | Auth endpoint |
| `http://localhost:8001/` | terminalApi (OODA, nowcast, assets) |
| `http://localhost:8002/health` | forecastingApi health |
| `http://localhost:8003/health` | pvInsightService health |
| `http://localhost:8005/` | anomalyModelService |
| `http://localhost:3000/` | Platform Health dashboard |
| `http://localhost:3000/api/status` | Health status probe |

### Remote access via SSH

On the Ubuntu edge host, use a Bash session with sudo access to install and start SSH. For an offline host, provision the SSH package before disconnecting.

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl is-active ssh
```

Expect `active`. If SSH fails to start, check `systemctl status ssh` on the edge host.

On the workstation, open a terminal to forward the web UI. Enter the SSH username and address for the edge host.

```bash
read -r -p "Edge SSH username: " EDGE_USER
read -r -p "Edge host address: " EDGE_HOST
ssh -N -L 8080:127.0.0.1:80 "${EDGE_USER}@${EDGE_HOST}"
```

The tunnel occupies this terminal. Leave it open and visit `http://127.0.0.1:8080` in your workstation browser. If the connection fails, check SSH access to the edge host and confirm that local port 8080 is free.

### Remote access via LAN

Find the device IP:

```bash
hostname -I   # on the edge device
```

Then open `http://<device-ip>/` from any machine on the same LAN.

### WAN access via jump host

```sshconfig
# ~/.ssh/config on your remote machine
Host edge-device
    HostName 127.0.0.1
    Port 22
    User <edge-user>
    ProxyJump <public-jump-host>
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

For production WAN access, consider WireGuard VPN or reverse SSH tunnel rather than exposing ports directly.

---

## Common Failures

| Symptom | Likely cause | Action |
|---|---|---|
| Bundle SHA-256 verification fails | Corrupt download or partial transfer | Re-download from the portal; compare the portal checksum |
| `missing image asoba/ona-edge-…` on compose up | Bundle load skipped or wrong tag | Repeat the bundle load step with the matching release tag |
| Auth login returns no token | `userManagement` not healthy | Check the authentication service logs and Nginx |
| Support asks for `git clone` | Wrong playbook | Redirect to this bundle-only path and the license portal |

---

## Next Steps

- [Architecture](./architecture) — understand the service map and data planes
- [Training CLI](./training-cli) — train site-specific LSTM and JEPA models (requires an Asoba-provided training runtime or internal environment)
- [SDK Edge Mode](./sdk) — connect the SDK to your edge deployment
