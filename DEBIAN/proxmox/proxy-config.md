# Proxmox VE Reverse Proxy & Ingress Configuration Guide

A comprehensive technical reference for configuring reverse proxies and ingress controllers in front of **Proxmox Virtual Environment (PVE)** (`:8006`), including HTTP/1.1 WebSocket upgrade headers, forwarding headers, response security headers, and multi-platform configuration examples.

---

## Table of Contents

1. [Architecture & Traffic Flow](#1-architecture--traffic-flow)
2. [Header Priority & Impact Matrix](#2-header-priority--impact-matrix)
3. [Request Headers Breakdown (Proxy -> Proxmox)](#3-request-headers-breakdown-proxy---proxmox)
4. [Response Security Headers Breakdown (Proxy -> Client)](#4-response-security-headers-breakdown-proxy---client)
5. [Platform-Specific Configuration Examples](#5-platform-specific-configuration-examples)
    - [Nginx / Kubernetes Ingress](#nginx--kubernetes-ingress)
    - [HAProxy](#haproxy)
    - [Traefik v3](#traefik-v3)
    - [Caddy](#caddy)
    - [Synology DSM Reverse Proxy](#synology-dsm-reverse-proxy)
6. [Timeout, Buffer & Upload Tuning](#6-timeout-buffer--upload-tuning)
7. [Troubleshooting Decision Tree & Common Pitfalls](#7-troubleshooting-decision-tree--common-pitfalls)

---

## 1. Architecture & Traffic Flow

Proxmox VE serves both its REST API/ExtJS web interface and interactive console streams (**noVNC**, **xterm.js**, **SPICE**) over HTTPS on port `8006`. Because interactive consoles rely on persistent WebSocket tunnels, the reverse proxy must seamlessly transition HTTP/1.1 requests into bidirectional WebSocket streams while preserving original client metadata.

```
+-------------------+       HTTPS (443)        +-------------------------+
|                   | -----------------------> |                         |
|   Client Browser  |   TLS Termination &      |      Reverse Proxy      |
|  (ExtJS / noVNC)  |   Security Headers       | (Nginx/HAProxy/Traefik) |
|                   | <----------------------- |                         |
+-------------------+                          +-------------------------+
                                                            |
                              +-----------------------------+-----------------------------+
                              |                                                           |
                              v                                                           v
             [ Standard HTTPS API / UI ]                                 [ WebSocket Tunnel (WSS) ]
             - Host: $host                                               - Upgrade: $http_upgrade
             - X-Forwarded-Proto: https                                  - Connection: "upgrade"
             - X-Real-IP / X-Forwarded-For                               - Long Read/Tunnel Timeouts
                              |                                                           |
                              +-----------------------------+-----------------------------+
                                                            |
                                                            v
                                               +-------------------------+
                                               |   Proxmox VE Backend    |
                                               | https://<PVE_IP>:8006   |
                                               |  (pveproxy daemon)      |
                                               +-------------------------+
```

---

## 2. Header Priority & Impact Matrix

The chart below visualizes the operational criticality of each header category and what breaks when a header is omitted or misconfigured.

```
Header Criticality & Functional Impact
=============================================================================================
Upgrade                 [####################] 100% (CRITICAL) -> Breaks noVNC/xterm.js
Connection              [####################] 100% (CRITICAL) -> Breaks WebSocket handshake
Host                    [##################--]  90% (CRITICAL) -> Breaks auth cookies/redirects
X-Forwarded-Proto       [################----]  80% (HIGH)     -> Mixed-content / cookie flags
X-Real-IP               [############--------]  60% (MEDIUM)   -> Logs show proxy IP only
X-Forwarded-For         [############--------]  60% (MEDIUM)   -> Breaks fail2ban / audit logs
X-Forwarded-Host        [########------------]  40% (LOW)      -> Needed for multi-hop proxies
X-Forwarded-Port        [######--------------]  30% (LOW)      -> Needed on non-443 ports
---------------------------------------------------------------------------------------------
HSTS                    [##############------]  70% (SECURITY) -> Enforces HTTPS transport
X-Frame-Options         [##############------]  70% (SECURITY) -> Use SAMEORIGIN (never DENY)
X-Content-Type-Options  [##########----------]  50% (SECURITY) -> Safe MIME sniffing block
Referrer-Policy         [##########----------]  50% (SECURITY) -> Protects internal hostnames
Content-Security-Policy [!! DANGER ZONE !!---]   0% (CAUTION)  -> Strict CSP = White Screen!
=============================================================================================
```

---

## 3. Request Headers Breakdown (Proxy -> Proxmox)

These headers are injected by the reverse proxy on upstream requests sent to `https://<PROXMOX_IP>:8006`.

| Header Name | Standard Value | Requirement | Protocol Layer | Detailed Functional Role |
| :--- | :--- | :--- | :--- | :--- |
| **`Upgrade`** | `$http_upgrade` | **Required** | Hop-by-Hop (HTTP/1.1) | Requests that `pveproxy` switch from HTTP/1.1 to the `websocket` protocol for noVNC, xterm.js, and SPICE consoles. |
| **`Connection`** | `"upgrade"` *(or mapped)* | **Required** | Hop-by-Hop (HTTP/1.1) | Marks `Upgrade` as a hop-by-hop header so the proxy forwards the protocol switch rather than stripping it. |
| **`Host`** | `$host` | **Required** | End-to-End | Preserves the external FQDN requested by the browser so Proxmox issues `PVEAuthCookie` for the right domain. |
| **`X-Forwarded-Proto`** | `https` *(or `$scheme`)* | **Recommended** | End-to-End | Notifies Proxmox that the client session is encrypted over HTTPS even if SSL is terminated at the edge proxy. |
| **`X-Real-IP`** | `$remote_addr` | **Recommended** | End-to-End | Passes the single immediate client IP address to Proxmox authentication logs (`/var/log/pveproxy/access.log`). |
| **`X-Forwarded-For`** | `$proxy_add_x_forwarded_for` | **Recommended** | End-to-End | Appends the originating client IP to any existing proxy chain so `fail2ban` can ban attackers instead of the proxy. |
| **`X-Forwarded-Host`** | `$host` | **Optional** | End-to-End | Provides a fallback original hostname when chained proxies or CDNs rewrite the primary `Host` header. |
| **`X-Forwarded-Port`** | `$server_port` *(e.g., `443`)* | **Optional** | End-to-End | Communicates the external listening port when Proxmox is exposed on a custom port (e.g., `8443`). |

### Dynamic Connection Mapping (Best Practice)
Instead of hardcoding `Connection "upgrade"` for every static asset request, use a conditional map so standard HTTP requests keep normal keep-alive/close semantics while WebSocket requests upgrade cleanly:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

---

## 4. Response Security Headers Breakdown (Proxy -> Client)

When an ingress controller applies global security headers to responses returning to the client browser, Proxmox's **ExtJS 7** frontend has specific compatibility constraints.

| Header Name | Recommended Value | Compatibility | Failure Mode if Misconfigured |
| :--- | :--- | :--- | :--- |
| **`Strict-Transport-Security`** | `max-age=31536000; includeSubDomains` | **Safe** | None (assuming valid TLS certificate on proxy). |
| **`X-Frame-Options`** | `SAMEORIGIN` | **Safe** | Setting `DENY` blocks Proxmox from rendering embedded noVNC/xterm.js console iframes inside the main UI. |
| **`X-Content-Type-Options`** | `nosniff` | **Safe** | None; all Proxmox JS/CSS bundles are served with accurate MIME types. |
| **`Referrer-Policy`** | `strict-origin-when-cross-origin` | **Safe** | None; prevents internal cluster URLs from leaking when opening external Proxmox docs. |
| **`Permissions-Policy`** | `geolocation=(), microphone=(), camera=()` | **Safe** | Avoid blocking `clipboard-read` or `clipboard-write` if you use copy/paste inside noVNC/xterm.js. |
| **`Content-Security-Policy`** | *Omit, or permit `'unsafe-eval'` & `'unsafe-inline'`* | **High Risk** | Proxmox's ExtJS framework uses dynamic `eval()` and inline styles. Strict CSP policies cause a **blank white screen** after login. |

---

## 5. Platform-Specific Configuration Examples

### Nginx / Kubernetes Ingress

#### Standard Nginx Virtual Host
```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl http2;
    server_name pve.example.com;

    ssl_certificate     /etc/ssl/certs/pve.example.com.crt;
    ssl_certificate_key /etc/ssl/private/pve.example.com.key;

    # Safe Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        proxy_pass https://192.168.10.10:8006;
        proxy_ssl_verify off;
        proxy_http_version 1.1;

        # WebSocket Headers
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Standard Forwarding Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # Proxmox Tuning
        proxy_redirect off;
        proxy_buffering off;
        proxy_request_buffering off;
        client_max_body_size 0;
        proxy_connect_timeout 3600s;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

#### Kubernetes NGINX Ingress Annotations
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: proxmox-ingress
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    nginx.ingress.kubernetes.io/proxy-ssl-verify: "off"
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
spec:
  rules:
    - host: pve.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: proxmox-service
                port:
                  number: 8006
```

---

### HAProxy

HAProxy automatically handles `Upgrade` and `Connection` headers in `mode http` when communicating over HTTP/1.1. Ensure `timeout tunnel` is configured for persistent WebSocket sessions.

```haproxy
frontend https_in
    bind *:443 ssl crt /etc/haproxy/certs/pve.example.com.pem alpn h2,http/1.1
    mode http

    # Forwarding Headers
    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Forwarded-Port %[dst_port]
    option forwardfor

    # Safe Security Headers
    http-response set-header Strict-Transport-Security "max-age=31536000; includeSubDomains"
    http-response set-header X-Frame-Options "SAMEORIGIN"
    http-response set-header X-Content-Type-Options "nosniff"
    http-response set-header Referrer-Policy "strict-origin-when-cross-origin"

    acl is_pve hdr(host) -i pve.example.com
    use_backend proxmox_backend if is_pve

backend proxmox_backend
    mode http
    balance roundrobin
    timeout server 3600s
    timeout tunnel 3600s
    server pve01 192.168.10.10:8006 ssl verify none check
```

---

### Traefik v3

```yaml
http:
  routers:
    proxmox:
      rule: "Host(`pve.example.com`)"
      entryPoints:
        - websecure
      service: proxmox-svc
      middlewares:
        - proxmox-headers
      tls: {}

  middlewares:
    proxmox-headers:
      headers:
        stsSeconds: 31536000
        stsIncludeSubdomains: true
        frameDeny: false
        customFrameOptionsValue: "SAMEORIGIN"
        contentTypeNosniff: true
        referrerPolicy: "strict-origin-when-cross-origin"
        customRequestHeaders:
          X-Forwarded-Proto: "https"

  services:
    proxmox-svc:
      loadBalancer:
        serversTransport: insecure-skip-verify
        servers:
          - url: "https://192.168.10.10:8006"

serversTransports:
  insecure-skip-verify:
    insecureSkipVerify: true
```

---

### Caddy

Caddy v2 automatically forwards `Host`, `X-Forwarded-For`, `X-Forwarded-Proto`, and WebSocket `Upgrade`/`Connection` headers out of the box.

```caddyfile
pve.example.com {
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        X-Frame-Options "SAMEORIGIN"
        X-Content-Type-Options "nosniff"
        Referrer-Policy "strict-origin-when-cross-origin"
        -Server
    }

    reverse_proxy https://192.168.10.10:8006 {
        transport http {
            tls_insecure_skip_verify
        }
    }
}
```

---

### Synology DSM Reverse Proxy

When configuring **Control Panel > Login Portal > Advanced > Reverse Proxy** on Synology DSM:

1. **General Tab:**
    - **Source:** `HTTPS`, Hostname `pve.example.com`, Port `443`
    - **Destination:** `HTTPS`, Hostname `<PROXMOX_IP>`, Port `8006`
2. **Custom Header Tab:** Click **Create > WebSocket** to auto-populate:
    - `Upgrade`: `$http_upgrade`
    - `Connection`: `$connection_upgrade`
    - *(Optional)* Add `X-Forwarded-Proto`: `https` and `X-Real-IP`: `$remote_addr`
3. **Advanced Settings Tab:** Increase **Proxy read timeout** and **Proxy send timeout** from `60` seconds to `3600` seconds so console sessions do not disconnect every minute.

---

## 6. Timeout, Buffer & Upload Tuning

Headers alone are not enough for full Proxmox functionality. Compare default proxy behaviors against Proxmox operational requirements below:

| Parameter | Typical Proxy Default | Recommended Proxmox Value | Operational Reason |
| :--- | :--- | :--- | :--- |
| **HTTP Version** | HTTP/1.0 or HTTP/2 | **HTTP/1.1** (Backend) | WebSocket `Upgrade` handshakes require HTTP/1.1 between proxy and `pveproxy`. |
| **Backend TLS Verify** | `on` (Strict) | **`off` / `insecure`** | Proxmox uses a self-signed internal CA by default (`pve-root-ca.pem`). |
| **Max Body / Upload Size** | `1 MB` – `100 MB` | **`0` (Unlimited)** | Uploading ISO images or VM backups via the web UI often exceeds 4 GB–50 GB. |
| **Proxy / Request Buffering** | `on` | **`off`** | Prevents the proxy from spooling multi-gigabyte ISO uploads to disk before forwarding. |
| **Read / Tunnel Timeout** | `60s` | **`3600s` (1 Hour)** | Prevents idle noVNC / xterm.js SSH shells from dropping every 60 seconds. |

---

## 7. Troubleshooting Decision Tree & Common Pitfalls

```
[ Symptom Observed ]
        |
        +---> 1. Web UI loads, but noVNC / xterm.js shows "Failed to connect to server" (Code 1006)
        |        |--> CAUSE: Missing Upgrade / Connection headers or HTTP/2 forced to backend.
        |        +--> FIX: Enforce HTTP/1.1 to backend + pass Upgrade & Connection headers.
        |
        +---> 2. Console connects, then disconnects every 60 seconds when idle
        |        |--> CAUSE: Default 60s proxy read/tunnel timeout.
        |        +--> FIX: Set proxy_read_timeout / timeout tunnel to 3600s.
        |
        +---> 3. Login succeeds, followed immediately by a blank white screen
        |        |--> CAUSE: Strict Content-Security-Policy blocking ExtJS eval() or inline styles.
        |        +--> FIX: Remove CSP header or allow 'unsafe-eval' and 'unsafe-inline'.
        |
        +---> 4. Console area inside VM summary tab is blank or shows "Refused to display in a frame"
        |        |--> CAUSE: X-Frame-Options set to DENY.
        |        +--> FIX: Change X-Frame-Options to SAMEORIGIN.
        |
        +---> 5. HTTP 413 Request Entity Too Large when uploading an ISO image
        |        |--> CAUSE: Default client_max_body_size limit on proxy.
        |        +--> FIX: Set client_max_body_size 0 and disable request buffering.
        |
        +---> 6. HTTP 502 Bad Gateway immediately on every request
                 |--> CAUSE: Proxy connecting to http:// instead of https:// on port 8006, or failing SSL verify.
                 +--> FIX: Ensure upstream scheme is https:// and disable backend cert verification (or trust PVE CA).
```
