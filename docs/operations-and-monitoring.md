# Operations, Monitoring & Backup Runbook

This document captures the operational configuration for automated daily backups, Prometheus/Grafana cluster monitoring, and host networking on the three-node Proxmox VE cluster.

> [!NOTE]
> Source snippets from team notes (`scripts.txt`, excluded via `.gitignore` because it contained a local credential) had two truncated bash scripts (`…`). Only verified configuration parameters, `systemd` units, and deployment commands are reproduced below.

---

## 1. Automated Daily System Backups (`systemd`)

Backups are scheduled via a `systemd` oneshot service and persistent timer running `/usr/local/sbin/daily_backup.sh` at **02:15:00** daily.

### Script Configuration Summary (`/usr/local/sbin/daily_backup.sh`)

- **Strict mode & permissions:** `set -Eeuo pipefail`, `umask 077`, requires root (`EUID -eq 0`)
- **Archive directory:** `/var/backups/admin-backups` (`chmod 700`)
- **Log file:** `/var/log/daily-backup.log` (`chmod 600`)
- **Archive naming:** `backup_DD_MM_YYYY_HH_MM.tar` (written via `.tmp` staging file)
- **Retention policy:** `RETENTION_DAYS=30`

> *(The remainder of `daily_backup.sh`—overlap locking, `tar` source paths, and retention cleanup—was truncated in the shared team snippet and should be completed/verified on the host before deploying.)*

### `systemd` Service Unit (`/etc/systemd/system/daily-backup.service`)

```ini
[Unit]
Description=Daily System Logs and Configuration Backup
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/daily_backup.sh
User=root
```

### `systemd` Timer Unit (`/etc/systemd/system/daily-backup.timer`)

```ini
[Unit]
Description=Run the daily backup every day

[Timer]
OnCalendar=--* 02:15:00
Persistent=true
Unit=daily-backup.service

[Install]
WantedBy=timers.target
```

### Verification & Activation Commands

```bash
chmod 700 /usr/local/sbin/daily_backup.sh
bash -n /usr/local/sbin/daily_backup.sh
/usr/local/sbin/daily_backup.sh
ls -lh /var/backups/admin-backups/

systemctl daemon-reload
systemctl enable --now daily-backup.timer
systemctl status daily-backup.timer
systemctl list-timers daily-backup.timer
```

---

## 2. Proxmox Cluster Monitoring Stack (Prometheus + Grafana + PVE Exporter)

Observability is deployed on an Ubuntu Server host using Docker Compose under `/opt/proxmox-monitoring`.

### Deployment Configuration (`deploy-monitoring.sh` Header)

- **Monitored Proxmox Nodes:**
  - `NODE1="192.168.1.4"`
  - `NODE2="192.168.1.5"`
  - `NODE3="192.168.1.6"`
- **Proxmox API Identity:**
  - `PVE_USER="monitoring@pve"`
  - `PVE_TOKEN_NAME="prometheus"`
  - *(Store the API token secret / password in `/opt/proxmox-monitoring/.env` with `chmod 600`—never commit secrets to version control.)*
- **Directory Layout (`/opt/proxmox-monitoring`):**
  - `compose.yaml`
  - `prometheus/prometheus.yml`
  - `pve.yml`
  - `.env`
  - `backups/`
  - `logs/`

### Deployment & Status Check

```bash
chmod +x deploy-monitoring.sh
sudo ./deploy-monitoring.sh

cd /opt/proxmox-monitoring
sudo docker compose --env-file .env ps
```

---

## 3. Host Interface & Default Route Troubleshooting

Recorded network interface bring-up and default-route adjustment commands used during lab connectivity configuration (replace interface names and gateway IP to match the target host):

```bash
ip link show
ip link set <interface> up
ip neigh show dev <interface>
ip route del default
ip route add default via <gateway_ip> dev <interface>
```
