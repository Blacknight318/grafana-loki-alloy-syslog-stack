# Ubuntu VM and Network Setup

Use Ubuntu Server LTS rather than Alpine for predictable Docker packaging, Netplan networking, familiar troubleshooting tools, and straightforward vendor-supported Docker installation.

## Recommended baseline

- Ubuntu Server 24.04 LTS or the current supported Ubuntu Server LTS
- UEFI VM firmware
- Static IP configured according to the site's network policy; do not use DHCP
- 4 vCPU, 12 GB RAM, and 100 GB SSD/NVMe-backed storage for an initial 14-day retention target
- `open-vm-tools` when virtualized on VMware

Keep the VM on a management/server VLAN with routing only from approved sender and administrator networks. Disable unnecessary VM integration features such as clipboard sharing, shared folders, USB passthrough, drag/drop, and promiscuous mode.

## Static Netplan example

During Ubuntu installation, select a static IPv4 address. To change it later, first identify the NIC with `ip -br link`, then adapt the installed Netplan file (often `/etc/netplan/50-cloud-init.yaml`). Substitute every placeholder before applying it.

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 192.0.2.10/24
      routes:
        - to: default
          via: 192.0.2.1
      nameservers:
        addresses:
          - 192.0.2.53
          - 192.0.2.54
```

Validate before committing a remote network change:

```bash
sudo netplan try
# Confirm management connectivity in a second session, then accept.
```

Afterward:

```bash
ip -br address
ip route
resolvectl status
```

Do not use public DNS or direct Internet NTP pools when the VM is intended to use approved internal infrastructure.

## Firewall policy

Preserve an existing upstream VLAN/firewall design. If host-level UFW is also desired, allow only the management and sender subnets; do not publish these services to the Internet.

Required inbound paths:

- TCP 22 from the approved administration subnet
- TCP 3000 from approved Grafana users
- TCP 514 from Cisco and other TCP syslog senders
- UDP 514 from UniFi SIEM/syslog senders

Loki port 3100 is intentionally not published. Alloy diagnostics remain on loopback port 12345.

## Docker bootstrap

Copy this repository to the VM. Review the installer, then run:

```bash
sudo ./scripts/install-ubuntu-docker.sh
# Log out/in so docker-group membership takes effect.
docker compose version
```

If Docker is already installed, keep the existing supported installation and skip the installer.

## Stack setup

```bash
cp .env.example .env
chmod 600 .env
# Set a strong GRAFANA_ADMIN_PASSWORD and the VM's actual GRAFANA_ROOT_URL.
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Use `docker compose up -d --pull never` only after the three required images have been staged locally.
