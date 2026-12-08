# Complete Guide: Secure mTLS Access to a Remote RHEL Docker Daemon from macOS (Private LAN + VPN)

This guide provides a production-ready, defense-in-depth configuration for connecting a **macOS** Docker CLI to a remote **Red Hat Enterprise Linux (RHEL)** Docker Engine using **mutual TLS (mTLS)** over TCP port 2376.

It is designed for environments where the RHEL host lives on a **private LAN** and is also reachable via a **VPN** that terminates into the same private network. The certificate Subject Alternative Names (SANs), firewall rules, and Docker contexts are structured so the same client certificates and daemon configuration work cleanly over both paths.

---

## Table of Contents

1. [Architectural Rationale & Security Principles](#1-architectural-rationale--security-principles)
2. [Prerequisites & Network Assumptions](#2-prerequisites--network-assumptions)
3. [Step 1 – Generate CA, Server, and Client Certificates (RHEL)](#3-step-1--generate-ca-server-and-client-certificates-rhel)
4. [Step 2 – Install Certificates, Configure dockerd, SELinux & firewalld (RHEL)](#4-step-2--install-certificates-configure-dockerd-selinux--firewalld-rhel)
5. [Step 3 – Transfer Certificates & Create Docker Contexts (macOS)](#5-step-3--transfer-certificates--create-docker-contexts-macos)
6. [Verification & Daily Operations](#6-verification--daily-operations)
7. [Operational Caveats (macOS ↔ RHEL)](#7-operational-caveats-macos--rhel)
8. [Automation Scripts](#8-automation-scripts)
9. [Hardening Checklist & Best Practices](#9-hardening-checklist--best-practices)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Architectural Rationale & Security Principles

### Why mTLS is mandatory

- Access to the Docker API is **root-equivalent**. Any client that can talk to the daemon can start privileged containers, mount the host filesystem, and effectively own the machine.
- Standard TLS only authenticates the **server**. Mutual TLS additionally requires the client to present a certificate signed by a private Certificate Authority that the daemon trusts.
- Docker’s `--tlsverify` flag enforces this check. Without a valid client certificate the connection is dropped.

### Port choice

| Port | Purpose                  | Recommendation     |
|------|--------------------------|--------------------|
| 2375 | Unencrypted Docker API   | **Never expose**   |
| 2376 | TLS-encrypted Docker API | Use exclusively    |

### Certificate design

- **Private CA** – You control issuance. No public CA is involved.
- **Server certificate** – `extendedKeyUsage = serverAuth` + SANs that cover every reachable name/IP (LAN IP, VPN IP, internal hostname, localhost).
- **Client certificate** – `extendedKeyUsage = clientAuth`. A compromised client cert cannot impersonate the server.
- Long-lived certificates (10 years) are acceptable when the CA private key is stored offline / in a password manager and access is tightly controlled.


### Architectural Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontFamily': 'arial', 'fontSize': '14px' }}}%%
flowchart TB
    %% Styling Definitions
    classDef macNode fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1
    classDef netNode fill:#FFF8E1,stroke:#F57F17,stroke-width:2px,stroke-dasharray: 5 5,color:#E65100
    classDef secNode fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
    classDef rhelNode fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef pkiNode fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px,color:#4A148C
    classDef noteNode fill:#FFFDE7,stroke:#FBC02D,stroke-width:1px,color:#333333

    %% ==========================================
    %% 1. PKI TRUST ANCHOR (OFFLINE / PRIVATE CA)
    %% ==========================================
    subgraph PKI ["🔐 Private PKI Trust Chain (OpenSSL RSA-4096 / SHA-256)"]
        direction LR
        CA["<b>Private Root CA</b><br/>ca.pem (Public) + ca-key.pem (Offline)<br/><i>CN=docker-ca</i>"]:::pkiNode
        ClientCert["<b>Client Certificate</b><br/>cert.pem + key.pem<br/><i>extendedKeyUsage = clientAuth</i>"]:::pkiNode
        ServerCert["<b>Server Certificate</b><br/>server-cert.pem + server-key.pem<br/><i>extendedKeyUsage = serverAuth</i><br/><i>SANs: LAN IP, VPN IP, FQDN, 127.0.0.1</i>"]:::pkiNode

        CA -- "Signs" --> ClientCert
        CA -- "Signs" --> ServerCert
    end

    %% ==========================================
    %% 2. CLIENT WORKSTATION (macOS)
    %% ==========================================
    subgraph macOS ["💻 Local Workstation (macOS)"]
        direction TB
        DockerCLI["<b>Docker CLI</b><br/><i>docker ps / build / compose</i>"]:::macNode
        
        subgraph Contexts ["Docker Contexts (~/.docker/contexts/meta/)"]
            CtxLAN["<b>Context: rhel-lan</b><br/>tcp://&lt;RHEL_LAN_IP&gt;:2376"]:::macNode
            CtxVPN["<b>Context: rhel-vpn</b><br/>tcp://&lt;RHEL_VPN_IP&gt;:2376"]:::macNode
        end

        MacCerts["<b>Local Client Cert Store</b><br/>~/.docker/certs/rhel/<br/>ca.pem (0444), cert.pem (0444), key.pem (0400)"]:::pkiNode
        MacNote["📝 <b>macOS Operational Notes:</b><br/>• Local Docker Desktop daemon is NOT used<br/>• Use --platform linux/amd64 on Apple Silicon<br/>• Bind mounts resolve on RHEL, not macOS"]:::noteNode

        DockerCLI --> CtxLAN
        DockerCLI --> CtxVPN
        MacCerts -. "Loaded by CLI" .-> Contexts
    end

    %% ==========================================
    %% 3. NETWORK TRANSPORT LAYER
    %% ==========================================
    subgraph Network ["🌐 Encrypted Transport Paths (TCP Port 2376)"]
        direction LR
        PathLAN["<b>Path A: Direct Private LAN</b><br/>Subnet: 192.168.x.0/24<br/><i>Low latency, high bandwidth</i>"]:::netNode
        PathVPN["<b>Path B: VPN Tunnel to LAN</b><br/>Subnet: 10.x.x.0/24 → LAN<br/><i>Double-encrypted (VPN + mTLS)</i>"]:::netNode
    end

    %% ==========================================
    %% 4. REMOTE HOST (RHEL)
    %% ==========================================
    subgraph RHEL ["🐧 Remote Docker Host (RHEL)"]
        direction TB
        Firewall["<b>firewalld (Rich Rules)</b><br/>ALLOW TCP 2376 ONLY from LAN & VPN CIDRs<br/>DROP all other external TCP 2376 traffic"]:::secNode
        
        subgraph DaemonLayer ["Systemd & SELinux Hardened Daemon"]
            Dockerd["<b>dockerd Engine</b><br/>-H fd:// -H tcp://0.0.0.0:2376<br/><i>--tlsverify enforced</i>"]:::rhelNode
            RhelCerts["<b>RHEL Server Cert Store</b><br/>/etc/docker/certs/ (root:root)<br/>ca.pem, server-cert.pem, server-key.pem<br/><i>SELinux: container_var_lib_t (restorecon)</i>"]:::pkiNode
            Containers["<b>RHEL Containers & Volumes</b><br/>Root-level host execution"]:::rhelNode
        end

        RhelNote["📝 <b>RHEL Security Notes:</b><br/>• Port 2375 (unencrypted) remains closed<br/>• Rejects clients without CA-signed cert.pem<br/>• Systemd drop-in clears default ExecStart="]:::noteNode

        Firewall -- "Permits authorized subnet" --> Dockerd
        RhelCerts -. "Verifies client & proves identity" .-> Dockerd
        Dockerd --> Containers
    end

    %% ==========================================
    %% CROSS-BOUNDARY CONNECTIONS
    %% ==========================================
    CtxLAN == "mTLS Handshake<br/>(Verifies SAN = LAN IP)" ==> PathLAN
    CtxVPN == "mTLS Handshake<br/>(Verifies SAN = VPN IP)" ==> PathVPN

    PathLAN ==> Firewall
    PathVPN ==> Firewall

    %% Distribution of signed certs from PKI to endpoints
    ClientCert -. "scp transfer" .-> MacCerts
    ServerCert -. "Installed in /etc/docker/certs" .-> RhelCerts

```

### Docker Contexts vs. environment variables

Modern Docker CLI supports **contexts**. A context stores the remote endpoint + certificate paths. Switching contexts is atomic and does not pollute your shell environment. Legacy `DOCKER_HOST` / `DOCKER_TLS_VERIFY` / `DOCKER_CERT_PATH` variables still work but are more error-prone when you also run Docker Desktop / OrbStack / Colima locally.

### RHEL-specific controls

- SELinux must label `/etc/docker/certs/` correctly (`restorecon`).
- `firewalld` should restrict port 2376 to the private LAN and VPN subnets rather than opening it to the world.
- Systemd drop-in overrides are the cleanest way to add the TCP listener without fighting the vendor unit file.

---

## 2. Prerequisites & Network Assumptions

Replace the placeholders below with your real values before running any commands.

```bash
# === Network topology (edit these) ===
SERVER_FQDN="docker.internal.example.com"   # internal DNS name (preferred)
SERVER_LAN_IP="10.10.10.50"                 # RHEL host on private LAN
SERVER_VPN_IP="10.8.0.10"                   # RHEL host when reached via VPN (if different)
LAN_CIDR="10.10.10.0/24"                    # private LAN subnet
VPN_CIDR="10.8.0.0/24"                      # VPN client subnet (adjust to your VPN)
# =====================================
```

**Assumptions**

- RHEL host has a static private IP and is reachable both on the LAN and through the VPN.
- You can SSH into the RHEL host from your Mac (either on LAN or over VPN).
- Docker Engine is already installed on RHEL (`docker` package or Docker CE).
- Your Mac has the official Docker CLI (Docker Desktop, OrbStack, Colima, or the standalone CLI).
- You will use the **same client certificate** for both LAN and VPN access.

---

## 3. Step 1 – Generate CA, Server, and Client Certificates (RHEL)

Log into the RHEL host and run the following as a normal user (sudo will be used only where required).

```bash
mkdir -p ~/docker-tls && cd ~/docker-tls

# ------------------------------------------------------------------
# 1. Certificate Authority
# ------------------------------------------------------------------
echo "[1/4] Generating CA..."
openssl genrsa -aes256 -out ca-key.pem 4096
openssl req -new -x509 -days 3650 -key ca-key.pem -sha256 -out ca.pem \
  -subj "/CN=rhel-docker-ca"

# ------------------------------------------------------------------
# 2. Server certificate (covers LAN + VPN + localhost)
# ------------------------------------------------------------------
echo "[2/4] Generating Server Certificate..."
openssl genrsa -out server-key.pem 4096
openssl req -subj "/CN=${SERVER_FQDN}" -sha256 -new -key server-key.pem -out server.csr

cat > extfile.cnf <<EOF
subjectAltName = DNS:${SERVER_FQDN},IP:${SERVER_LAN_IP},IP:${SERVER_VPN_IP},IP:127.0.0.1
extendedKeyUsage = serverAuth
EOF

openssl x509 -req -days 3650 -sha256 -in server.csr \
  -CA ca.pem -CAkey ca-key.pem -CAcreateserial \
  -out server-cert.pem -extfile extfile.cnf

# ------------------------------------------------------------------
# 3. Client certificate (for macOS)
# ------------------------------------------------------------------
echo "[3/4] Generating Client Certificate..."
openssl genrsa -out key.pem 4096
openssl req -subj '/CN=macos-client' -new -key key.pem -out client.csr

echo "extendedKeyUsage = clientAuth" > extfile-client.cnf

openssl x509 -req -days 3650 -sha256 -in client.csr \
  -CA ca.pem -CAkey ca-key.pem -CAcreateserial \
  -out cert.pem -extfile extfile-client.cnf

# ------------------------------------------------------------------
# 4. Cleanup & permissions
# ------------------------------------------------------------------
echo "[4/4] Cleaning up and locking permissions..."
rm -f server.csr client.csr extfile.cnf extfile-client.cnf ca.srl

chmod 0400 ca-key.pem key.pem server-key.pem
chmod 0444 ca.pem server-cert.pem cert.pem

echo "Done. Keep ca-key.pem and its passphrase safe."
```

**Security notes**

- Protect `ca-key.pem` with a strong passphrase and store it offline or in a password manager.
- Anyone who obtains both the CA key and passphrase can mint new client certificates that grant full control of the Docker host.
- The client private key (`key.pem`) must never leave your control.

---

## 4. Step 2 – Install Certificates, Configure dockerd, SELinux & firewalld (RHEL)

### 4.1 Install server-side certificates

```bash
sudo mkdir -p /etc/docker/certs
sudo cp ~/docker-tls/{ca.pem,server-cert.pem,server-key.pem} /etc/docker/certs/
sudo chown -R root:root /etc/docker/certs
sudo chmod 0400 /etc/docker/certs/server-key.pem
sudo chmod 0444 /etc/docker/certs/{ca.pem,server-cert.pem}

# Critical on RHEL – restore SELinux labels
sudo restorecon -Rv /etc/docker/certs
```

### 4.2 Systemd drop-in for the Docker daemon

RHEL’s `docker.service` already contains `-H fd://`. You must clear the existing `ExecStart` before adding the TLS listener.

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d

sudo tee /etc/systemd/system/docker.service.d/override.conf > /dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd \
  -H fd:// \
  -H tcp://0.0.0.0:2376 \
  --tlsverify \
  --tlscacert=/etc/docker/certs/ca.pem \
  --tlscert=/etc/docker/certs/server-cert.pem \
  --tlskey=/etc/docker/certs/server-key.pem
EOF
```

Reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
sudo systemctl status docker --no-pager
```

Confirm the daemon is listening:

```bash
sudo ss -tlnp | grep 2376
# or
sudo netstat -tlnp | grep 2376
```

### 4.3 Restrict port 2376 with firewalld (LAN + VPN only)

Open the port only to the private LAN and VPN subnets:

```bash
# Remove any previous unrestricted rule if present
sudo firewall-cmd --permanent --remove-port=2376/tcp 2>/dev/null || true

# Allow from private LAN
sudo firewall-cmd --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"${LAN_CIDR}\" port protocol=\"tcp\" port=\"2376\" accept"

# Allow from VPN subnet
sudo firewall-cmd --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"${VPN_CIDR}\" port protocol=\"tcp\" port=\"2376\" accept"

sudo firewall-cmd --reload
sudo firewall-cmd --list-rich-rules
```

If your VPN uses a different address family or you need to lock to a single client IP, adjust the rich rules accordingly.

---

## 5. Step 3 – Transfer Certificates & Create Docker Contexts (macOS)

On your Mac, open Terminal.

### 5.1 Create a secure local certificate directory and copy files

```bash
mkdir -p ~/.docker/certs/rhel-remote

# Replace with your actual SSH user and reachable address (LAN or VPN)
scp your-user@${SERVER_LAN_IP}:~/docker-tls/{ca.pem,cert.pem,key.pem} \
    ~/.docker/certs/rhel-remote/

chmod 0400 ~/.docker/certs/rhel-remote/key.pem
chmod 0444 ~/.docker/certs/rhel-remote/{ca.pem,cert.pem}
```

### 5.2 Create Docker contexts

You can create one context that works for both paths (recommended) or two separate contexts.

**Single context (works over LAN or VPN as long as the name/IP matches a SAN):**

```bash
docker context create rhel-remote \
  --description "RHEL Docker Host (mTLS – LAN/VPN)" \
  --docker "host=tcp://${SERVER_FQDN}:2376,ca=$HOME/.docker/certs/rhel-remote/ca.pem,cert=$HOME/.docker/certs/rhel-remote/cert.pem,key=$HOME/.docker/certs/rhel-remote/key.pem"
```

**Optional – explicit LAN and VPN contexts** (useful when the hostname resolves differently):

```bash
docker context create rhel-lan \
  --description "RHEL via Private LAN" \
  --docker "host=tcp://${SERVER_LAN_IP}:2376,ca=$HOME/.docker/certs/rhel-remote/ca.pem,cert=$HOME/.docker/certs/rhel-remote/cert.pem,key=$HOME/.docker/certs/rhel-remote/key.pem"

docker context create rhel-vpn \
  --description "RHEL via VPN" \
  --docker "host=tcp://${SERVER_VPN_IP}:2376,ca=$HOME/.docker/certs/rhel-remote/ca.pem,cert=$HOME/.docker/certs/rhel-remote/cert.pem,key=$HOME/.docker/certs/rhel-remote/key.pem"
```

### 5.3 Activate and test

```bash
# Quick test without changing default context
docker --context rhel-remote info

# Switch permanently
docker context use rhel-remote
docker version
docker ps

# List contexts (* = active)
docker context ls

# Switch back to local Docker Desktop / OrbStack / Colima
docker context use default
```

---

## 6. Verification & Daily Operations

```bash
# Confirm you are talking to the remote daemon
docker context show
docker info | grep -E 'Name:|Server Version|Operating System|Architecture'

# Useful aliases (add to ~/.zshrc)
alias dctx='docker context'
alias dremote='docker --context rhel-remote'
```

Common daily workflow:

```bash
docker context use rhel-remote   # work on the RHEL host
# ... build, run, compose, etc. ...
docker context use default       # back to local
```

---

## 7. Operational Caveats (macOS ↔ RHEL)

| Topic             | Detail                                                                                                                                                                                            |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Architecture**  | Apple Silicon = `linux/arm64`. Most RHEL servers = `linux/amd64`. Builds run on the *remote* architecture when the remote context is active. Use multi-arch base images or explicit `--platform`. |
| **Bind mounts**   | Paths in `-v` / `--mount` are resolved on the **RHEL host**, not on your Mac.                                                                                                                     |
| **Build context** | `docker build .` tars the local directory and streams it over TLS. Always maintain a good `.dockerignore`.                                                                                        |
| **Compose**       | `docker compose` respects the active context. Prefer `docker --context rhel-remote compose up -d` when you want to be explicit.                                                                   |
| **VPN latency**   | Large image builds or volume transfers over VPN will be slower. Prefer LAN when possible.                                                                                                         |
| **DNS**           | Prefer the internal FQDN in the context so the same context works on both LAN and VPN (provided the name resolves correctly in both networks).                                                    |

---

## 8. Automation Scripts

### 8.1 RHEL server setup script

Save as `setup-rhel-docker-mtls.sh` on the RHEL host, make executable, and edit the variables at the top.

```bash
#!/usr/bin/env bash
set -euo pipefail

# === EDIT THESE ===
SERVER_FQDN="docker.internal.example.com"
SERVER_LAN_IP="10.10.10.50"
SERVER_VPN_IP="10.8.0.10"
LAN_CIDR="10.10.10.0/24"
VPN_CIDR="10.8.0.0/24"
DAYS_VALID=3650
WORK_DIR="$HOME/docker-tls"
DAEMON_CERT_DIR="/etc/docker/certs"
# ==================

mkdir -p "$WORK_DIR"
cd "$WORK_DIR"

echo "[1/5] Generating CA..."
openssl genrsa -aes256 -out ca-key.pem 4096
openssl req -new -x509 -days "$DAYS_VALID" -key ca-key.pem -sha256 -out ca.pem \
  -subj "/CN=rhel-docker-ca"

echo "[2/5] Generating Server Certificate..."
openssl genrsa -out server-key.pem 4096
openssl req -subj "/CN=$SERVER_FQDN" -sha256 -new -key server-key.pem -out server.csr

cat > extfile.cnf <<EOF
subjectAltName = DNS:$SERVER_FQDN,IP:$SERVER_LAN_IP,IP:$SERVER_VPN_IP,IP:127.0.0.1
extendedKeyUsage = serverAuth
EOF

openssl x509 -req -days "$DAYS_VALID" -sha256 -in server.csr \
  -CA ca.pem -CAkey ca-key.pem -CAcreateserial \
  -out server-cert.pem -extfile extfile.cnf

echo "[3/5] Generating Client Certificate..."
openssl genrsa -out key.pem 4096
openssl req -subj '/CN=macos-client' -new -key key.pem -out client.csr
echo "extendedKeyUsage = clientAuth" > extfile-client.cnf

openssl x509 -req -days "$DAYS_VALID" -sha256 -in client.csr \
  -CA ca.pem -CAkey ca-key.pem -CAcreateserial \
  -out cert.pem -extfile extfile-client.cnf

echo "[4/5] Installing certificates & fixing SELinux..."
rm -f server.csr client.csr extfile.cnf extfile-client.cnf ca.srl
chmod 0400 ca-key.pem key.pem server-key.pem
chmod 0444 ca.pem server-cert.pem cert.pem

sudo mkdir -p "$DAEMON_CERT_DIR"
sudo cp ca.pem server-cert.pem server-key.pem "$DAEMON_CERT_DIR/"
sudo chown -R root:root "$DAEMON_CERT_DIR"
sudo chmod 0400 "$DAEMON_CERT_DIR/server-key.pem"
sudo chmod 0444 "$DAEMON_CERT_DIR"/{ca.pem,server-cert.pem}
sudo restorecon -Rv "$DAEMON_CERT_DIR"

echo "[5/5] Configuring systemd + firewalld..."
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/override.conf > /dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd \
  -H fd:// \
  -H tcp://0.0.0.0:2376 \
  --tlsverify \
  --tlscacert=/etc/docker/certs/ca.pem \
  --tlscert=/etc/docker/certs/server-cert.pem \
  --tlskey=/etc/docker/certs/server-key.pem
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker

sudo firewall-cmd --permanent --remove-port=2376/tcp 2>/dev/null || true
sudo firewall-cmd --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"${LAN_CIDR}\" port protocol=\"tcp\" port=\"2376\" accept"
sudo firewall-cmd --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"${VPN_CIDR}\" port protocol=\"tcp\" port=\"2376\" accept"
sudo firewall-cmd --reload

echo
echo "=== Complete ==="
echo "Copy these three files to your Mac:"
echo "  $WORK_DIR/ca.pem"
echo "  $WORK_DIR/cert.pem"
echo "  $WORK_DIR/key.pem"
echo
echo "Protect ca-key.pem and its passphrase."
```

### 8.2 macOS client setup helper

```bash
#!/usr/bin/env bash
# setup-macos-docker-context.sh
set -euo pipefail

REMOTE_USER="your-user"
REMOTE_HOST="10.10.10.50"          # LAN IP or VPN IP or FQDN
CONTEXT_NAME="rhel-remote"
CERT_DIR="$HOME/.docker/certs/rhel-remote"
SERVER_FQDN="docker.internal.example.com"   # must match a SAN

mkdir -p "$CERT_DIR"
scp "${REMOTE_USER}@${REMOTE_HOST}:~/docker-tls/{ca.pem,cert.pem,key.pem}" "$CERT_DIR/"
chmod 0400 "$CERT_DIR/key.pem"
chmod 0444 "$CERT_DIR"/{ca.pem,cert.pem}

docker context create "$CONTEXT_NAME" \
  --description "RHEL Docker Host (mTLS – LAN/VPN)" \
  --docker "host=tcp://${SERVER_FQDN}:2376,ca=${CERT_DIR}/ca.pem,cert=${CERT_DIR}/cert.pem,key=${CERT_DIR}/key.pem"

echo "Context '$CONTEXT_NAME' created."
echo "Test with:  docker --context $CONTEXT_NAME info"
echo "Activate:   docker context use $CONTEXT_NAME"
```

---

## 9. Hardening Checklist & Best Practices

- [ ] CA private key (`ca-key.pem`) is passphrase-protected and stored offline / in a secrets manager.
- [ ] Client private key on the Mac has mode `0400` and lives only under `~/.docker/certs/`.
- [ ] Server certificate SANs include every reachable name and IP (LAN, VPN, FQDN, 127.0.0.1).
- [ ] `firewalld` rich rules limit port 2376 to LAN + VPN CIDRs only.
- [ ] SELinux labels restored with `restorecon`.
- [ ] No residual `DOCKER_HOST` / `DOCKER_TLS_*` variables in shell profiles that could conflict with contexts.
- [ ] Regularly rotate client certificates if a machine is lost or a developer leaves.
- [ ] Prefer the internal FQDN in the Docker context so the same context works on both LAN and VPN.
- [ ] Keep Docker Engine and the CLI updated; TLS stack improvements land in both.
- [ ] Consider additional network controls (VPN split-tunnel restrictions, host-based firewalls, or a reverse proxy with client-cert auth if the threat model requires it).

---

## 10. Troubleshooting

| Symptom                                       | Likely cause                                                               | Fix                                                                                    |
|-----------------------------------------------|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| `x509: certificate is valid for ..., not ...` | Hostname/IP used in `host=` does not appear in the server certificate SANs | Regenerate server cert with the missing name/IP or use a name that is already present  |
| `remote error: tls: bad certificate`          | Client certificate missing, wrong CA, or wrong key                         | Verify the three files under `~/.docker/certs/...` and that the context points at them |
| Connection refused / timeout                  | firewalld, wrong IP, or daemon not listening                               | `ss -tlnp \| grep 2376` on RHEL; check rich rules; confirm VPN is up                   |
| SELinux denial in `/var/log/audit/audit.log`  | Labels not restored                                                        | `sudo restorecon -Rv /etc/docker/certs`                                                |
| Docker starts but TLS options ignored         | Systemd override not loaded or conflicting `daemon.json`                   | `systemctl cat docker`; ensure the drop-in is the only place that defines hosts        |
| Architecture mismatch on build                | Building on arm64 Mac against amd64 RHEL without multi-arch                | Use `--platform linux/amd64` or multi-arch base images                                 |

---

## Quick Reference – One-liner status checks

**On RHEL**

```bash
sudo systemctl status docker --no-pager
sudo ss -tlnp | grep 2376
sudo firewall-cmd --list-rich-rules
ls -lZ /etc/docker/certs/
```

**On macOS**

```bash
docker context ls
docker --context rhel-remote info
docker --context rhel-remote version
```

---
