# Grafana + Loki + Alloy Syslog Stack

A portable self-hosted syslog investigation stack for a dedicated **Ubuntu Server VM**:

- **Grafana** supplies the LAN-only search and dashboard UI.
- **Loki** stores logs on local Docker volumes with an explicit retention period.
- **Grafana Alloy** receives syslog and forwards it to Loki.

It reflects the established split receiver design:

- **UDP 514** → raw **UniFi** records, labeled `source="unifi"`
- **TCP 514** → raw **Cisco** records, labeled `source="cisco"`

TCP is preferred whenever a sender supports it. Keep labels low-cardinality: do not add client IPs, MAC addresses, usernames, or full messages as Loki labels.

## Security boundary

Syslog is normally unauthenticated. This package deliberately publishes syslog on the LAN so network devices can reach it, but it must **not** be exposed through WAN rules, a public reverse proxy, or Cloudflare Tunnel.

Grafana also binds to the LAN by default. Restrict TCP/3000 at the host firewall to trusted management subnets, or place Grafana behind an authenticated TLS proxy before wider use. Loki is private to the Compose network. Alloy's diagnostic UI binds only to `127.0.0.1` by default.

`.env` contains the Grafana password. It is ignored by Git. Do not commit, upload, or paste it into tickets/chat.

## Recommended deployment target

Use an Ubuntu Server LTS VM rather than Alpine. Ubuntu supplies an uncomplicated static-Netplan workflow, familiar operational tooling, and a vendor-supported Docker Engine/Compose installation path.

Start with **4 vCPU, 12 GB RAM, and 100 GB SSD/NVMe-backed storage** for the default 14-day retention target. Configure the VM with a static IP according to the site's network policy; do not use DHCP.

Follow [Ubuntu VM and network setup](docs/ubuntu-vm-setup.md) before starting the stack. It includes a static Netplan example, network/firewall scope, and an Ubuntu-only Docker bootstrap script.

## Prerequisites

- Ubuntu Server LTS VM and Docker Engine with the Compose plugin
- Docker Compose v2: `docker compose version`
- Host firewall access for:
  - TCP 3000 from trusted management clients
  - TCP 514 from Cisco and other TCP syslog senders
  - UDP 514 from UniFi SIEM/syslog senders

## First start

```bash
cd grafana-loki-alloy-syslog-stack
cp .env.example .env
# Edit .env: set a unique GRAFANA_ADMIN_PASSWORD and correct GRAFANA_ROOT_URL.
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Open the address specified by `GRAFANA_ROOT_URL`, then sign in using `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD`. Loki is automatically provisioned as the default datasource.

For offline/pre-staged images, load all three images first, then use:

```bash
docker compose up -d --pull never
```

## Configuration

Copy `.env.example` to `.env`; the principal values are:

- `GRAFANA_ADMIN_PASSWORD`: required unique Grafana password.
- `GRAFANA_BIND_ADDRESS` / `GRAFANA_PORT`: Grafana listener. Default is LAN-reachable `0.0.0.0:3000`.
- `GRAFANA_ROOT_URL`: exact URL users browse to. Set this before first use.
- `LOKI_RETENTION`: Loki retention in Go duration syntax; default `336h` is 14 days.
- `SYSLOG_UDP_PORT` / `SYSLOG_TCP_PORT`: host ports mapped to Alloy. They default to standard syslog port 514.
- `ALLOY_HTTP_BIND_ADDRESS` / `ALLOY_HTTP_PORT`: Alloy diagnostics; keep it loopback-only unless actively troubleshooting.
- `*_IMAGE`: deliberately pinned image tags. Upgrade only after testing the Compose/configuration on a non-production host.

If port 514 is already in use, change the affected `SYSLOG_*_PORT` value and update the sender configuration. Check listeners before starting:

```bash
# Linux
sudo ss -lntup | grep -E ':(514|3000|12345)\b' || true
```

## Validation

After startup:

```bash
docker compose ps
docker compose logs --tail=100 alloy
# Linux listener check
sudo ss -lntup | grep -E ':(514|3000|12345)\b'
```

Send a local TCP test from a Linux host with `logger`:

```bash
logger --tcp --server 127.0.0.1 --port 514 --tag SYSLOG_TEST_ALLOY_LOKI_GRAFANA 'TCP test from logger'
```

In Grafana **Explore**, choose Loki and query:

```logql
{job="syslog", source="cisco"}
```

For a UniFi UDP test or an actual UniFi SIEM event, query:

```logql
{job="syslog", source="unifi"}
```

Before changing network-device settings, confirm Alloy is `Up`, the intended port is published (`docker compose port alloy 1514` and `docker compose port --protocol udp alloy 1514`), and an arriving test record appears in Grafana.

## Sender onboarding

1. Start with a test event from one Linux host.
2. Add one Cisco device over TCP and verify its event text and source label.
3. Add UniFi output over UDP and verify it appears under `source="unifi"`.
4. Add additional standard syslog senders gradually and monitor volume/disk growth.

Cisco example:

```cisco
logging host <syslog-host-ip> transport tcp port 514
logging trap informational
send log 6 SYSLOG_TEST_ALLOY_LOKI_GRAFANA
```

Cisco IOS-style records and UniFi CEF output use raw framing in this deployment. That is intentional: it preserves message content and accommodates nonstandard sender framing. Do not mix the two source classes; their separate static labels make dashboards and queries unambiguous.

## Cisco dashboard import

The package includes the established [Cisco Syslog Trends (Loki) v2 dashboard](dashboards/Cisco_Syslog_Trends_Grafana_Dashboard_v2.json) as an importable JSON export. It is not provisioned automatically, so the Grafana administrator can explicitly choose the target datasource during import.

1. In Grafana, open **Dashboards → New → Import**.
2. Upload `dashboards/Cisco_Syslog_Trends_Grafana_Dashboard_v2.json`.
3. Map the dashboard's `Loki` input to the provisioned Loki datasource.
4. Save it.

The dashboard parses Cisco IOS/IOS-XE-style messages at query time. It expects Cisco messages from the Alloy TCP listener and retains parsed fields as query-time values rather than high-cardinality Loki labels.

## Operations

```bash
# Follow ingestion logs
docker compose logs -f alloy

# Stop without deleting data
docker compose down

# Stop and delete all retained Loki/Grafana/Alloy data -- destructive
docker compose down -v

# Update pinned images only after editing .env and testing
docker compose pull
docker compose up -d
```

Monitor Docker volume growth before increasing retention. Zabbix or Home Assistant should handle health alerting; this stack is intended for log search and incident investigation.

## Repository contents

```text
compose.yaml                 Service topology and host bindings
.env.example                 Customizable, non-secret template
config/config.alloy          Syslog listeners and Loki forwarding
config/loki.yml              Local Loki storage and retention policy
config/datasources.yml       Grafana Loki datasource provisioning
dashboards/                  Importable Cisco Syslog Trends (Loki) v2 export
docs/ubuntu-vm-setup.md      Ubuntu VM sizing, static network, and Docker setup
scripts/install-ubuntu-docker.sh  Ubuntu-only Docker Engine + Compose bootstrap
.gitignore                   Prevents committing the real .env
```
