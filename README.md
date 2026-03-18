# Node Exporter Full (OSX)

macOS (Darwin) adaptation of the popular [Node Exporter Full](https://grafana.com/grafana/dashboards/1860) dashboard (ID 1860) by rfmoz.

**Grafana Dashboard ID: 25026** | [View on Grafana.com](https://grafana.com/grafana/dashboards/25026)

## Why?

The original Node Exporter Full dashboard is designed for Linux and uses metrics from `/proc/meminfo`, PSI, systemd, and netstat that don't exist on macOS. Most panels show "No data" on a Mac. This dashboard fixes that.

## What's different?

- **Memory metrics** replaced with macOS equivalents: `node_memory_active_bytes`, `node_memory_wired_bytes`, `node_memory_compressed_bytes`, `node_memory_inactive_bytes`, `node_memory_free_bytes`
- **RAM Used gauge** uses `(wired + active + compressed) / total`
- **Memory Pressure panel** shows swap in/out rates as a proxy
- **Thermal CPU Throttle panel** using `node_thermal_cpu_speed_limit_ratio`
- **Battery section** (macOS-specific): charge %, health %, charging state, time remaining, current draw, power source
- **Disk device regex** fixed to match macOS `disk0`/`disk1` naming
- **OS info panel** showing macOS version and build
- **Disk errors/retries** panels for early disk failure warning
- **Network drops** panel
- **Filesystem purgeable space** (APFS-specific)
- **Alert History** panel showing fired alert events
- **Linux-only sections removed**: Memory Meminfo, Memory Vmstat, System Timesync, System Processes, Hardware Misc, Systemd, Network Sockstat, Network Netstat, PSI

## Sections

| Section | Panels | Description |
|---------|--------|-------------|
| Quick overview | 6 gauges + 5 stats | CPU, RAM, SWAP, Disk, Uptime, macOS version |
| Basic charts | 4 | CPU, Memory, Network, Disk time series |
| CPU / Memory / Net / Disk | 9 | Detailed breakdowns |
| System Misc | 1 | System load with CPU core count |
| Storage Disk | 5 | IOps, throughput, wait time, errors, retries |
| Storage Filesystem | 4 | Usage, read-only status, inodes, purgeable space |
| Network Traffic | 5 | Packets, errors, multicast, collisions, drops |
| Node Exporter | 5 | Scrape metrics |
| Battery (macOS) | 7 | Charge, health, charging state, time remaining, current, power source |

## Alert Rules (optional)

The dashboard pairs well with these Grafana alert rules:

| Alert | Condition | For | Severity |
|-------|-----------|-----|----------|
| CPU High | > 80% | 5m | warning |
| RAM High | > 85% | 5m | warning |
| Disk Full | < 10% free | 5m | critical |
| Battery Low | < 20% and not charging | 2m | warning |
| Battery Health Degraded | < 80% max capacity | 1h | warning |
| Thermal Throttle Active | speed limit ratio < 1 | 2m | warning |
| Disk Errors Detected | error rate > 0 | 1m | critical |
| Heavy Swap Activity | swap out > 10MB/s | 5m | warning |

## Requirements

- [Prometheus node_exporter](https://github.com/prometheus/node_exporter) running on macOS
- Grafana 10+ with a Prometheus datasource

### Install node_exporter on macOS

```bash
brew install node_exporter
brew services start node_exporter
```

Default endpoint: `http://localhost:9100/metrics`

### Prometheus scrape config

```yaml
scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
```

## Import

1. In Grafana, go to **Dashboards > Import**
2. Enter dashboard ID **25026** or upload `node-exporter-full-osx.json`
3. Select your Prometheus datasource
4. Click **Import**

## Credits

Based on [Node Exporter Full](https://grafana.com/grafana/dashboards/1860) by [rfmoz](https://github.com/rfmoz/grafana-dashboards).

## License

[Apache License 2.0](LICENSE) (same as the original dashboard)
