# Production Homelab Infrastructure

Self-hosted Docker Compose stack running 17 containers on Ubuntu 24.04 LTS.

## Stack
- **Privacy Layer**: Gluetun VPN, SearXNG, Vaultwarden, Twingate, Cloudflare Tunnel
- **Data Services**: Immich, NocoDB, Obsidian, n8n
- **Infrastructure**: PostgreSQL, Redis, Gotenberg

## Security
- Zero-trust networking via Twingate
- VPN routing for privacy services
- Firewall rules restrict Docker ports to LAN only
- No open inbound ports (Cloudflare Tunnel outbound only)

## Hardware
Dell OptiPlex 5050 | i5-7500 | 8GB RAM | 1TB SSD | Ubuntu 24.04 LTS

## Skills Demonstrated
Docker orchestration, Linux security hardening, zero-trust networking, infrastructure automation, self-hosting best practices
