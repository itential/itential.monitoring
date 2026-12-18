# itential.monitoring - Ansible Collection

## Overview

`itential.monitoring` (namespace: `itential`) installs and configures three independent, optional monitoring stacks for Itential Platform and its supporting hosts. None of them are required for Itential Platform to operate.

| Stack | Components | Purpose |
|-------|-----------|---------|
| Prometheus / Grafana | Prometheus, Grafana, node/process/redis/mongodb exporters | Metrics and dashboards |
| ELK | Elasticsearch, Logstash, Kibana, Filebeat | Centralized log aggregation and search |
| Loki / Alloy | Loki, Alloy | Lightweight log aggregation, integrated with Grafana |

Stacks can be deployed independently or together. Prometheus, Grafana, Loki, Elasticsearch, Logstash and Kibana each go on dedicated hosts (Prometheus and Grafana, or Grafana and Loki, may be co-located) and should not be co-located with Itential application hosts. Exporters, Filebeat and Alloy go on the Itential hosts.

## Collection Metadata

| Field | Value |
|-------|-------|
| Namespace / name | `itential.monitoring` |
| Version | `1.1.0` (`galaxy.yml`) |
| Min ansible-core | `>=2.9.10` (`meta/runtime.yml`) |
| Galaxy `dependencies` | none declared |
| Required manually | `prometheus.prometheus` collection `>=0.22.0` |
| Repository | GitLab `itential/platform-engineering/ansible/collections/itential.monitoring`; the working tree also has a `.github/` workflow |

`prometheus.prometheus` is not installed automatically. Install it before running any Prometheus playbook:

```bash
ansible-galaxy collection install prometheus.prometheus
```

On macOS, GNU tar is required locally (`brew install gnu-tar`, then put its `gnubin` on `PATH`).

## Playbook Inventory

| Playbook | FQCN | Hosts | Description |
|----------|------|-------|-------------|
| `prometheus_site.yml` | `itential.monitoring.prometheus_site` | - | Prometheus stack: exporters, then Prometheus, then Grafana |
| `prometheus_exporters.yml` | `itential.monitoring.prometheus_exporters` | see Exporters below | Install node, process, redis and mongodb exporters |
| `prometheus.yml` | `itential.monitoring.prometheus` | `prometheus` | Install Prometheus and generate scrape config |
| `grafana.yml` | `itential.monitoring.grafana` | `grafana` | Install Grafana, Prometheus datasource, dashboards |
| `elk.yml` | `itential.monitoring.elk` | - | ELK stack: Elasticsearch, Logstash, Kibana, Filebeat |
| `elasticsearch.yml` / `logstash.yml` / `kibana.yml` | `itential.monitoring.<name>` | `elasticsearch` / `logstash` / `kibana` | Individual ELK components |
| `filebeat.yml` | `itential.monitoring.filebeat` | `redis*, mongodb*, platform*, iag5*, etcd*` | Filebeat plus per-host-type input configs |
| `loki.yml` | `itential.monitoring.loki` | `loki`, then `grafana` | Install Loki, then provision the Loki datasource in Grafana |
| `alloy.yml` | `itential.monitoring.alloy` | `redis*, mongodb*, platform*, iag5*` | Install Alloy on application nodes |

`prometheus_site.yml` covers only the Prometheus stack. There is no combined playbook for all three stacks.

## Roles Summary

| Role | Purpose |
|------|---------|
| `prometheus` | Wraps `prometheus.prometheus.prometheus`; adds a scrape config built dynamically from inventory groups |
| `grafana` | Installs Grafana from the RPM repo; provisions the Prometheus datasource and bundled dashboards; `loki_datasource` tasks file adds Loki |
| `elasticsearch` | Elastic package repo install; single-node or multi-node cluster |
| `logstash` | Installs Logstash, deploys the Itential pipeline, manages the keystore |
| `kibana` | Installs Kibana and connects it to Elasticsearch |
| `filebeat` | Installs Filebeat; drop-in inputs under `/etc/filebeat/inputs.d/`, one tasks file per host type |
| `loki` | Single-node Loki, binary from GitHub releases, systemd service |
| `alloy` | Installs Grafana Alloy; ships journal and app logs to Loki; stops and disables Promtail |

Each role has its own `CLAUDE.md` and `README.md`. Read the role's `CLAUDE.md` before changing it.

## Exporters (prometheus_exporters.yml)

Exporter roles come from `prometheus.prometheus`; this collection only selects hosts and opens firewalld ports.

| Exporter | Port | Hosts |
|----------|------|-------|
| node | 9100 | `redis*, mongodb*, platform*, gateway, iag5_servers, iag5_runners, etcd` |
| process | 9256 | `platform*, gateway, iag5_servers, iag5_runners, etcd` |
| redis | 9121 | `redis*` (connects to the local Sentinel on `redis_sentinel` hosts) |
| mongodb | 9216 | `mongodb*` |

- `iag5_clients` is intentionally not monitored with exporters.
- etcd exposes its own metrics, so no exporter is installed; Prometheus scrapes `:2379/metrics` directly (see `roles/prometheus/CLAUDE.md`).
- The process exporter monitors all processes unless `process_exporter_names` is set in group vars.
- Exporter variables belong to the upstream roles. Redis needs `redis_monitor_user_enabled`, and MongoDB uses `mongodb_exporter_admin_password`. See the README.

## Inventory Conventions

Host patterns are shared across playbooks, so inventory group names matter.

| Group | Used by |
|-------|---------|
| `platform`, `platform_secondary` | exporters, filebeat, alloy |
| `gateway` | exporters (Gateway 4) |
| `iag5_servers`, `iag5_runners`, `iag5_clients` | filebeat, alloy; exporters use servers and runners only |
| `mongodb`, `mongodb_primary`, `mongodb_replica`, ... | exporters, filebeat, alloy |
| `redis_master`, `redis_replica`, `redis_sentinel` | exporters, filebeat, alloy |
| `etcd` | exporters, Prometheus etcd job; filebeat uses `etcd*` |
| `prometheus`, `grafana`, `loki`, `elasticsearch`, `logstash`, `kibana` | the matching server playbook |
| `vault` | node exporter scrape target only (no playbook installs it here) |

- Ansible host patterns match host names as well as groups. Wildcards such as `iag5*` and `etcd*` also match hosts whose names start that way. Prefer exact group names for new plays, as the exporter plays now do for iag5.
- Alloy log paths live in `playbooks/group_vars/<group>.yml` (adjacent to the playbooks, so they only apply when running playbooks from this collection). Only `alloy_loki_url` is required in the user's inventory.
- `example_inventories/{dev,stg,prod}/group_vars/elasticsearch.yml` are the only example inventories; the README has a full Prometheus example.

## Prometheus Scrape Config

`roles/prometheus/templates/scrape_configs.j2` builds the scrape config from inventory groups and writes `{{ prometheus_config_dir }}/scrape_configs/itential.yml`.

- Targets default to `inventory_hostname:<default port>`; a hostvar `<exporter>_web_listen_address` (`host:port`) overrides the whole target.
- Target lists are named `<thing>_exporter_targets`. Keep that naming for new jobs.
- Hosts that appear in several groups (for example `iag5_all`, or etcd co-located with an iag5 host) are de-duplicated when rendered.
- Details, group-to-job mapping and the etcd TLS variables: `roles/prometheus/CLAUDE.md`.

To check a template change without a Prometheus host, render it with `ansible <host> -m ansible.builtin.template` against a throwaway inventory (`ansible_connection: local`) and load defaults with `-e @roles/prometheus/defaults/main.yml`. Pipe ansible output through `| cat` if you see a "requires blocking IO" error.

## Grafana Dashboards

The role bundles its dashboards as JSON in `roles/grafana/files/definitions/default/` (IAP, MongoDB, node, Redis). The top-level `grafana-files/dashboards/` directory contains additional dashboard JSON exports that no role or playbook references.

## Conventions

- Every YAML file starts with the Itential copyright and GPL header comment, then `---`.
- Use FQCNs for modules and roles.
- Every role must have a `README.md`. The `role-readme-check` workflow fails PRs to `dev` without one, because Galaxy requires it.
- Lint with `ansible-lint`. The repo `.ansible-lint` downgrades `yaml[line-length]`, `var-naming[no-role-prefix]`, `meta-runtime[unsupported-version]` and `run-once[task]` to warnings.
- `CHANGELOG.md` is currently empty.
- Secrets (Logstash keystore, Elasticsearch passwords, exporter credentials) must be set with Ansible Vault in the user's inventory, never in the collection.

## Docs Index

| File | Contents |
|------|----------|
| `README.md` | Setup, role/variable reference, example inventory, how to run each stack |
| `docs/itential_elk_guide.md` | ELK deployment guide |
| `docs/itential_elk_hld.md`, `docs/itential_elk_lld.md` | ELK high-level and low-level design |
| `docs/itential_kibana_users_guide.md` | Using Kibana to investigate Itential Platform and Gateway issues |
| `docs/itential_loki_alloy_guide.md` | Loki / Alloy deployment guide |
