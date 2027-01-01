# Cattiva 🐱

Traefik + Xray deployment with Cloudflare DNS-01 ACME.

One command to deploy: VLESS+Reality, VMess+WS+TLS, and a camouflage static site.

## Quick Start

```bash
cp .env.example .env
# Edit .env with your values
docker compose up -d
```

## Architecture

```
              Traefik :443/tcp (ACME + routing)
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   HostSNI(cloudflare)    Host(domain) + WS     Host(domain)
   TCP passthrough   TLS + WS proxy        TLS + reverse proxy
        │                  │                  │
        ▼                  ▼                  ▼
  xray-reality:4433   xray-vmess:4443    nginx:alpine:80
  (VLESS+Reality)     (VMess+WS)         (static camouflage)

              hysteria :443/udp (QUIC, own TLS)
              └─ Hysteria 2 — bypasses Traefik entirely
```

Hysteria 2 speaks QUIC over UDP and terminates TLS itself, so Traefik cannot
route it. TCP 443 stays with Traefik and UDP 443 goes to the `hysteria`
service — both can use port 443 because TCP and UDP are separate protocol
spaces.

## Services

| Service | Image | Role |
|---|---|---|
| **traefik** | `traefik:v3.7` | Entry point :443/tcp, ACME, SNI routing, WS proxy |
| **xray-reality** | `xray-core:26.10.21` | VLESS+Reality |
| **xray-vmess** | `xray-core:26.10.21` | VMess+WS (TLS terminated by Traefik) |
| **hysteria** | `tobyxdd/hysteria:v2.13.0` | Hysteria 2 (QUIC/UDP), own TLS + ACME |
| **static** | `nginx:1.31-alpine` | Static camouflage page |
| **config-gen** | `python:3.15-alpine` | Generates configs on startup, auto-exits |

## Project Structure

```
cattiva/
├── .env.example            # Config template (safe to commit)
├── .env                    # Your secrets (gitignored)
├── docker-compose.yml
├── config-generator.py      # config-gen entry script
├── xray/
│   ├── reality.json.j2
│   └── vmess.json.j2
├── hysteria/
│   └── server.yaml.j2      # Hysteria 2 server config
├── traefik/
│   ├── traefik.yml.j2
│   └── dynamic/
│       ├── tcp-reality.yml.j2
│       └── http.yml.j2
└── www/
    └── index.html          # Camouflage site
```

## Generate Keys

```bash
# Reality key pair
docker run --rm --entrypoint /usr/local/bin/xray ghcr.io/xtls/xray-core:26.10.21 x25519

# UUIDs (one for VLESS, one for VMess)
docker run --rm --entrypoint /usr/local/bin/xray ghcr.io/xtls/xray-core:26.10.21 uuid

# Short ID (hex string, up to 16 chars)
openssl rand -hex 8

# Hysteria 2 password
openssl rand -base64 24
```

## Hysteria 2

There are no Hysteria-specific domain or port settings. The service reuses the
stack's existing values:

| What | Comes from |
|---|---|
| Certificate domain | `SITE_DOMAIN` |
| QUIC listen / published port | `PORT_HTTPS` |
| ACME account | `ACME_EMAIL`, `CF_DNS_API_TOKEN` |
| Client authentication | `HYSTERIA_PASSWORD` |

The certificate is issued and renewed automatically through Cloudflare DNS-01.
`SITE_DOMAIN` must point at this host with a **direct** (unproxied) DNS record,
because QUIC cannot traverse a Cloudflare proxy.

`HYSTERIA_PASSWORD` is therefore the only Hysteria setting to fill in.

Plain HTTP requests that reach the QUIC port are answered by the masquerade
handler, which proxies them to the `static` service on the compose network.
A probe therefore sees the same camouflage page Traefik serves for
`SITE_DOMAIN`, rather than an error that would identify the port as a proxy.

The client authenticates with that password. A client URI looks like:

```
hysteria2://<password>@<domain>:443/?sni=<domain>&insecure=0
```

If the domain's certificate is valid, no pinning is needed.
