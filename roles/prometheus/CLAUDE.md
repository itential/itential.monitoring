# prometheus role

## Purpose
Thin wrapper around the community `prometheus.prometheus.prometheus` role that adds an Itential-specific scrape config file dynamically built from the inventory.

## Key files
| File | Purpose |
|---|---|
| `defaults/main.yml` | Default exporter listen ports used when per-host overrides are absent |
| `tasks/main.yml` | Imports `prometheus.prometheus.prometheus`, deploys scrape config, ensures service running |
| `templates/scrape_configs.j2` | Builds `scrape_configs` YAML from inventory groups |
| `handlers/main.yml` | Single handler: Restart Prometheus |

## Scrape config generation
`scrape_configs.j2` reads these inventory groups to build static targets:
| Group | Jobs generated |
|---|---|
| `platform` | `node_exporter`, `process_exporter`, `iap_exporter` |
| `gateway` | `node_exporter`, `process_exporter` |
| `mongodb` | `node_exporter`, `mongo_exporter` |
| `redis_*` (all groups matching `^redis_.*`) | `node_exporter`, `redis_exporter` |
| `vault` | `node_exporter` |
| `iag5_servers`, `iag5_runners` (`iag5_clients` is intentionally not monitored; hosts in both groups are scraped once) | `node_exporter`, `process_exporter` |
| `etcd` | `node_exporter`, `process_exporter`, `etcd` (etcd's built-in `/metrics` on the client port) |

The scrape config file is written to `{{ prometheus_config_dir }}/scrape_configs/itential.yml`. `prometheus_config_dir` is provided by the upstream `prometheus.prometheus.prometheus` role.

## Per-host port overrides
Each exporter target uses `inventory_hostname:default_port` unless the host defines a matching hostvars override:
- `node_exporter_web_listen_address`
- `process_exporter_web_listen_address`
- `redis_exporter_web_listen_address`
- `mongodb_exporter_web_listen_address`
- `etcd_web_listen_address` (etcd metrics job)

When the override is set, its full value (host:port) is used as-is, unless the host part is a wildcard bind address (`0.0.0.0`, `[::]`, `::` or empty). The upstream exporter roles use these variable names for the bind address (default `0.0.0.0:<port>`), so in that case the `scrape_target` macro in the template uses `inventory_hostname` with the address's port.

Etcd hosts are grouped into jobs by the hostvar `prometheus_etcd_scrape_job_name` (default `etcd`); jobs render in sorted order. A job's `scheme` and `tls_config` come from `prometheus_etcd_job_settings[<job>]` (a dict on the Prometheus host), falling back to `prometheus_etcd_scheme` and `prometheus_etcd_tls_config`.

## Dependency
Requires `prometheus.prometheus` collection >= 0.22.0. Must be installed manually:
```bash
ansible-galaxy collection install prometheus.prometheus
```
This collection is not installed automatically as a dependency of `itential.monitoring`.

## Variables
All Prometheus server variables (`prometheus_config_dir`, `prometheus_system_user`, etc.) are owned by the upstream `prometheus.prometheus.prometheus` role. The variables defined in this role are the default exporter ports in `defaults/main.yml`, plus `prometheus_itential_platform_scheme` (`http`) and `prometheus_itential_platform_tls_config` (empty; rendered under the `iap_exporter` job when set), plus `prometheus_etcd_web_listen_port` (2379), `prometheus_etcd_scheme` (`http`), `prometheus_etcd_tls_config` (empty; rendered under an etcd job's `tls_config` when set, for TLS-enabled etcd) and `prometheus_etcd_job_settings` (empty; per-job `scheme`/`tls_config` overrides keyed by job name).
