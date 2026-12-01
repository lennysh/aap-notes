# AAP 2.7 — Containerized Enterprise Topology

Mermaid rendering of the Red Hat **container enterprise topology** for AAP 2.7. It matches the host groups in [`inventory-example`](inventory-example) (`automationgateway`, `automationcontroller`, `automationhub`, `automationeda`, `automationmetrics`, `execution_nodes`, `redis`), with an externally managed PostgreSQL database.

Reference: [Container enterprise topology (2.7)](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/plan-ref_cont_b_env_a) — infrastructure diagram, VM requirements, network ports, example inventory.

## Diagrams

Red Hat's single diagram is split by traffic type here so it stays readable when rendered. Colors match the Red Hat legend, and the lines follow the **Network ports** table in the reference.

| Color | Port | Purpose |
|-------|------|---------|
| Grey | 80/443 | HTTP(S) |
| Red | 27199 | Receptor: work / job execution (two-way) |
| Blue | 5432 | PostgreSQL database |
| Green | 6379 / 16379 | Redis: job control / data storage (16379 = Redis cluster bus) |

### 1. HTTP(S) and automation mesh (80/443, 27199)

```mermaid
flowchart TB
    LB["HAProxy load balancer<br/>(externally managed)"]

    subgraph GWT["Platform gateway"]
        direction LR
        GW1["gateway1<br/>+ Redis"]
        GW2["gateway2<br/>+ Redis"]
    end

    subgraph EDAT["Event-Driven Ansible"]
        direction LR
        EDA1["eda1<br/>+ Redis"]
        EDA2["eda2<br/>+ Redis"]
    end

    subgraph CTRLT["Automation controller"]
        direction LR
        CTRL1["controller1"]
        CTRL2["controller2"]
    end

    subgraph HUBT["Automation hub"]
        direction LR
        HUB1["hub1<br/>+ Redis"]
        HUB2["hub2<br/>+ Redis"]
    end

    MET["Metrics service<br/>metrics1"]

    subgraph MESH["Automation mesh"]
        direction LR
        HOP["hop1<br/>(hop node)"]
        EX1["exec1<br/>(execution node)"]
        EX2["exec2<br/>(execution node)"]
    end

    LB -->|80/443| GWT
    GWT -->|80/443| EDAT
    GWT -->|80/443| CTRLT
    GWT -->|80/443| HUBT
    GWT -->|80/443| MET
    EDAT -->|"80/443 launch jobs"| CTRLT
    EDAT -->|"80/443 decision envs"| HUBT
    CTRLT -->|"80/443 collections, EEs"| HUBT

    CTRLT <-->|27199| HOP
    CTRLT <-->|27199| EX2
    HOP <-->|27199| EX1

    linkStyle 0,1,2,3,4,5,6,7 stroke:#6a6e73,stroke-width:2px
    linkStyle 8,9,10 stroke:#c9190b,stroke-width:2px
```

Gateway also reaches each component's NGINX on 8080–8083 / 8443–8446 (see [Network ports](#network-ports)). Red Hat's diagram also draws **execution nodes → load balancer on 443**, which isn't in the ports table (see [Notes](#notes)).

### 2. PostgreSQL (5432)

```mermaid
flowchart LR
    GW["Platform gateway (x2)"]
    CTRL["Automation controller (x2)"]
    HUB["Automation hub (x2)"]
    EDA["Event-Driven Ansible (x2)"]
    MET["Metrics service (x1)"]
    PG[("PostgreSQL<br/>(externally managed)")]

    GW -->|"5432 gateway"| PG
    CTRL -->|"5432 awx"| PG
    HUB -->|"5432 pulp"| PG
    EDA -->|"5432 eda"| PG
    MET -->|"5432 metrics_service (rw)<br/>+ awx (read-only)"| PG

    linkStyle default stroke:#0066cc,stroke-width:2px
```

### 3. Redis cluster (6379, 16379)

```mermaid
flowchart TB
    GWC["Platform gateway<br/>containers"]
    EDAC["Event-Driven Ansible<br/>containers"]

    subgraph REDIS["Redis cluster: 6 nodes, 16379 cluster bus between every pair"]
        direction LR
        R1[("gateway1")]
        R2[("gateway2")]
        R3[("hub1")]
        R4[("hub2")]
        R5[("eda1")]
        R6[("eda2")]
    end

    GWC -->|6379| REDIS
    EDAC -->|6379| REDIS

    linkStyle default stroke:#3e8635,stroke-width:2px
    classDef redis fill:#e7f1fa,stroke:#73bcf7,color:#151515
    class R1,R2,R3,R4,R5,R6 redis
```

## Components

| VM count | Purpose | Inventory group |
|----------|---------|-----------------|
| 2 | Platform gateway with colocated Redis | `automationgateway` |
| 2 | Automation controller | `automationcontroller` |
| 1 | Metrics service | `automationmetrics` |
| 2 | Private automation hub with colocated Redis | `automationhub` |
| 2 | Event-Driven Ansible with colocated Redis | `automationeda` |
| 1 | Automation mesh hop node | `execution_nodes` (`receptor_type='hop'`) |
| 2 | Automation mesh execution node | `execution_nodes` |
| 1 | Externally managed database service | N/A |
| 1 | HAProxy load balancer in front of platform gateway (externally managed) | N/A |

**Per-VM minimum (Red Hat tested):** 16 GB RAM, 4 CPUs, 60 GB total disk (15 GB install dir if on a dedicated partition; `/var/tmp` 1 GB online or 10 GB bundled; temp dir 10 GB bundled), 3000 IOPS. Hop nodes have no RAM minimum; network latency matters more.

## Network ports

From the reference's *Network ports and protocols* table (all TCP).

| Port | Service | Source | Destination | Purpose |
|------|---------|--------|-------------|---------|
| 80/443 | HTTP(S) | HAProxy load balancer | Platform gateway | External load balancer access |
| 80/443 | HTTP(S) | Platform gateway | Automation controller | Gateway → controller |
| 80/443 | HTTP(S) | Platform gateway | Automation hub | Gateway → hub |
| 80/443 | HTTP(S) | Platform gateway | Metrics service | Internal routing for the dashboard |
| 80/443 | HTTP(S) | Platform gateway | Event-Driven Ansible | Gateway → EDA |
| 80/443 | HTTP(S) | Event-Driven Ansible | Automation hub | Pull decision environments |
| 80/443 | HTTP(S) | Event-Driven Ansible | Automation controller | Launch controller jobs |
| 80/443 | HTTP(S) | Automation controller | Automation hub | Pull collections and execution environment images |
| 8080/8443 | HTTP(S) | Platform gateway | Automation controller | Controller NGINX (`controller_nginx_http_port` / `controller_nginx_https_port`) |
| 8081/8444 | HTTP(S) | Platform gateway | Automation hub | Hub NGINX (`hub_nginx_http_port` / `hub_nginx_https_port`) |
| 8082/8445 | HTTP(S) | Platform gateway | Event-Driven Ansible | EDA NGINX (`eda_nginx_http_port` / `eda_nginx_https_port`) |
| 8083/8446 | HTTP(S) | Platform gateway | Platform gateway | Gateway NGINX (`gateway_nginx_http_port` / `gateway_nginx_https_port`) |
| 5432 | PostgreSQL | Platform gateway | External database | Gateway DB |
| 5432 | PostgreSQL | Automation controller | External database | Controller DB |
| 5432 | PostgreSQL | Automation hub | External database | Hub DB |
| 5432 | PostgreSQL | Event-Driven Ansible | External database | EDA DB |
| 5432 | PostgreSQL | Metrics service | External database | `metrics_service` (read/write) + controller `awx` DB (read-only) |
| 6379 | Redis | Platform gateway | Redis node | Gateway data storage / retrieval |
| 6379 | Redis | Event-Driven Ansible | Redis node | EDA job launching and data storage |
| 16379 | Redis | Redis node | Redis node | Redis cluster bus |
| 27199 | Receptor | Automation controller | Hop node and execution node | Direct controller peering; two-way, job distribution |
| 27199 | Receptor | Hop node | Execution node | Routed through hop node; two-way |
| 8448 | MCP (HTTPS) | Client | MCP server | MCP client connections (optional MCP server; not in diagram) |
| 443 | HTTPS | MCP server | Gateway load balancer | MCP server → platform API (not in diagram) |

If you change any port with an inventory variable, check the [inventory file variables appendix](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/install-assembly_appendix_inventory_file_vars) for conflicts.

## Notes

- **Redis HA:** 6 Redis VMs are required for an HA-compatible deployment. Here they are colocated on the gateway, hub and EDA hosts (`[redis]` group). Redis can go on any component VM except execution nodes or the database, or on dedicated VMs. **External Redis is not supported** for containerized AAP.
- **Redis clients:** the ports table lists only **platform gateway** and **Event-Driven Ansible** as 6379 clients; hub hosts the Redis nodes but isn't listed as a client.
- **Metrics service is single-host only:** put exactly one host in `[automationmetrics]`; more than one causes the scheduler to duplicate tasks. With `[automationcontroller]` present it's required unless `automationmetrics_skip_install=true` (see [README](README.md#version-notes-27-vs-26)).
- **Metrics service databases:** needs a `metrics_service` database (read/write, 40 GB recommended) and a read-only user (e.g. `ms_awx_readonly`) with `SELECT` on the controller `awx` database. Suggested external DB storage: gateway 20 GB, awx 80 GB, metrics_service 40 GB, pulp 60 GB, eda 20 GB (220 GB total).
- **Mesh layout:** one execution node routes through the hop node and the other connects directly to the controllers. Receptor traffic on 27199 is two-way.
- **Execution nodes → load balancer (443):** drawn in Red Hat's diagram but missing from the ports table, so it isn't drawn here; plan for it if your execution nodes reach the platform URL (e.g. pulling EEs from hub through the gateway).
- **Supported platforms:** RHEL 9.6+ or RHEL 10; x86_64 or AArch64 (no s390x/ppc64le in 2.7); external PostgreSQL 15, 16 or 17 with ICU support (16/17 need external backup/restore); IPv4, IPv6 or dual-stack.
