# AAP 2.7 — Containerized Installer Inventory Reference

Reference Ansible inventories for the **AAP 2.7 containerized installer** (`ansible-automation-platform-containerized-setup-2.7-*`).

Verified against installer dump: `ansible-automation-platform-containerized-setup-2.7-2`.

For OpenShift operator manifests, see [AAP 2.7 on OpenShift](../../openshift/AAP27/README.md). For the shared platform model and optional-variable catalog, see [AAP 2.6 containerized README](../AAP26/containerized/README.md). For maintenance when refreshing after installer updates, see [CONTAINERIZED_INVENTORY_CONTEXT.md](../../maintainer/CONTAINERIZED_INVENTORY_CONTEXT.md).

## Files

| File | Upstream equivalent | Topology |
|------|---------------------|----------|
| [inventory-example](inventory-example) | `inventory` | Enterprise — external PostgreSQL, Redis cluster, **Automation Metrics** |
| [inventory-growth-example](inventory-growth-example) | `inventory-growth` | Container growth — single host, managed `[database]`, metrics on same host |
| [migration-2.6-to-2.7.md](migration-2.6-to-2.7.md) | — | **2.6 → 2.7 inventory migration** — what to tweak before reusing a 2.6 inventory |
| [vars-example.yml](vars-example.yml) | — | YAML-only options (lists/dicts); all commented; use with `-e @vars.yml` |
| [extra-settings.md](extra-settings.md) | — | All `*_extra_settings` inventory vars — shapes, examples, documented knobs |
| [install-playbook-tasks.md](install-playbook-tasks.md) | `playbooks/install.yml` | Install playbook tasks in execution order (recursive role expansion) |
| [service-order.md](service-order.md) | — | Stop / start / restart order for `systemctl --user` units; `Requires=` coupling gotchas |
| [topology-enterprise.md](topology-enterprise.md) | — | Mermaid diagrams of the containerized enterprise topology (HTTP/mesh, PostgreSQL, Redis) + port matrix |

## Enabled settings (unchanged from upstream)

### Enterprise (`inventory-example`)

**Host groups:** `automationgateway`, `automationcontroller`, `execution_nodes`, `automationhub`, `automationeda`, **`automationmetrics`**, `redis`

**Required `[all:vars]`:** same component DB/admin/registry settings as 2.5/2.6, plus:

- `automationmetrics_pg_host`, `automationmetrics_pg_database`, `automationmetrics_pg_username`, `automationmetrics_pg_password`
- `automationmetrics_controller_read_pg_host`, `automationmetrics_controller_read_pg_password`

When `[automationcontroller]` is present, **Automation Metrics Service is required** unless you set `automationmetrics_skip_install=true` (documented in optional variables).

### Growth (`inventory-growth-example`)

**Host groups:** `automationgateway`, `automationcontroller`, `automationhub`, `automationeda`, **`automationmetrics`**, `database`

**Required `[all:vars]`:** growth defaults from 2.5/2.6, plus `automationmetrics_pg_host`, `automationmetrics_pg_password`, `automationmetrics_controller_read_pg_host`, and `automationmetrics_controller_read_pg_password`.

## Version notes (2.7 vs 2.6)

Full checklist (failure sequence, external-DB EDA gotchas, registry pins): **[migration-2.6-to-2.7.md](migration-2.6-to-2.7.md)**.

- **`[automationmetrics]`** is enabled in both starter inventories; with Controller present, preflight **requires** it unless `automationmetrics_skip_install=true` (and the group is empty).
- **EDA external Redis variables** (`eda_redis_*`) are removed; EDA uses PostgreSQL/dispatcherd (installer cleans legacy Redis artifacts).
- New **EDA event stream / event persistence** database variables (`eda_event_stream_pg_*`, `eda_event_persistence_*`); event-stream credentials are **required** for external DB without `postgresql_admin_password`.
- New **Lightspeed** timeout and BYOK variables (`lightspeed_streaming_timeout`, `lightspeed_chatbot_byok_image`, etc.).
- Default `registry_ns_aap` is `ansible-automation-platform-27` — remove any hardcoded `-26` override.

## Regenerate from catalog

```bash
cd /path/to/aap-notes/installer
python3 scripts/build_inventory.py --version 2.7
```

Variable definitions live in [`scripts/build_inventory.py`](../../scripts/build_inventory.py). See [CONTAINERIZED_INVENTORY_CONTEXT.md](../../maintainer/CONTAINERIZED_INVENTORY_CONTEXT.md) for the full workflow.

## Documentation

- [AAP 2.7 containerized installation](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/html/containerized_installation)
- [Inventory variables appendix (2.7)](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/html/containerized_installation/appendix-inventory-files-vars)
