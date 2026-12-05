# Environment Management

Environment Management is the control-plane repository for Codex-managed access to the home network and lab environment. The goal is to give Codex a structured, safe way to discover, monitor, configure, and automate the full platform over time.

## Purpose

This project is intended to become the single place where we define:

- Environment inventory and topology
- Access patterns for infrastructure and services
- Safe operational workflows for Codex
- Integration code for APIs, SSH-based administration, and service health checks

## Current Environment

### Core Infrastructure

| Component | Role | Address | Notes |
| --- | --- | --- | --- |
| COMMAND001 | Proxmox host | `192.168.1.110` | Physical server |
| APP001 | VM `101` | `192.168.1.200` | Stopped, automatic startup disabled |
| WEB001 | VM `201` | `192.168.1.210` | Stopped, automatic startup disabled |
| SQL001 | VM `202` | `192.168.1.202` | Stopped, automatic startup disabled |
| DNS001 | VM `203` | `192.168.1.203` | Running `bind9`, automatic startup enabled |
| Buffalo NAS | NAS | `192.168.1.50` | Model `LS210D`, SSH appears enabled |
| Ubiquiti Cloud Gateway Ultra | Network gateway | `192.168.1.1` | Desired API management target |

### Configured Proxmox VM Resources

APP001, WEB001, and SQL001 retain their disks and configured resources for manual restart. While stopped, they leave CPU and RAM available for Home Assistant.

| VM | VMID | CPU | RAM |
| --- | ---: | ---: | ---: |
| APP001 | 101 | 4 vCPU | 5 GB |
| WEB001 | 201 | 2 vCPU | 3 GB |
| SQL001 | 202 | 6 vCPU | 5 GB |
| DNS001 | 203 | 1 vCPU | 1 GB |

### Access and Service Notes

- Public-key SSH is configured for `COMMAND001` and the four VMs. Each VM must be running to accept SSH connections.
- `DNS001` runs `bind9`.
- The DNS zone `school.local` contains A records for the Proxmox server and VMs.
- Use direct Proxmox access on `COMMAND001` while the `proxmoxctl` helper on APP001 is offline.
- PostgreSQL on SQL001 is offline while the VM is stopped.
- Future work should establish Codex-managed access to:
  - Ubiquiti Cloud Gateway Ultra via its API
  - Buffalo NAS `LS210D` via SSH or another safe supported interface

## Project Structure

- `.codex/AGENTS.md` contains operational and safety guidance for Codex and other agents.
- `src/` contains implementation code for integrations, inventory handling, and automation.
- `src/inventory/` stores environment definitions and topology metadata.
- `src/integrations/` is reserved for service-specific connectors such as Proxmox, Ubiquiti, NAS, DNS, and PostgreSQL.
- `src/integrations/config/local.example.psd1` is the non-secret local configuration template for read-only probes.

## Initial Objectives

- Represent the home-lab inventory in code and configuration.
- Verify and document reachable management interfaces.
- Add safe read-only health and discovery operations first.
- Introduce configuration-changing operations only after explicit safeguards are defined.
- Build toward full Codex-assisted monitoring, management, and controlled configuration workflows.

## Suggested Next Steps

1. Capture machine-readable inventory and credentials strategy without committing secrets.
2. Discover where `proxmoxctl` lives and document how it should be invoked.
3. Prototype read-only checks for Proxmox, VMs, DNS, PostgreSQL, Ubiquiti, and the NAS.
4. Add explicit approval gates for any write operations against infrastructure.

## Status

The repository is initialized with documentation and source layout. Implementation code and environment-specific configuration should be added under `src/` as the project evolves.

## Discovery Snapshot

Read-only discovery was run on April 12, 2026 (America/Chicago) with these results:

- SSH access was verified to `APP001`, `WEB001`, `SQL001`, and `DNS001` as user `debian`.
- `COMMAND001` is reachable on SSH and now supports key-based login as `root`.
- `proxmoxctl` was found on `APP001` at `/home/debian/bin/proxmoxctl`.
- `proxmoxctl --help` confirmed available VM management commands including `vms`, `status`, `start`, `shutdown`, `config`, and resource updates.
- Direct Proxmox host access on `COMMAND001` confirmed `pve-manager` version `9.1.1` and the expected VM inventory through `qm list`.
- `DNS001` is running `bind9` and has the `school.local` zone defined in `/etc/bind/named.conf.local` with `/etc/bind/db.school.local`.
- `SQL001` reports PostgreSQL as active and has `psql` version `17.9`.
- The Ubiquiti gateway at `192.168.1.1` is reachable over HTTPS and identifies as UniFi OS model `UCG Ultra`.
- The official UniFi Network API is confirmed reachable with `X-API-KEY` authentication via `/proxy/network/integration/v1/sites`.
- The Buffalo NAS at `192.168.1.50` is reachable over HTTP, HTTPS did not respond successfully, and SSH on port `22` refused connections during this pass.

See `src/inventory/discovery-2026-04-12.md` for the detailed notes and follow-up items.

## Incident Journal

The May 9, 2026 Proxmox host crash investigation is captured in `src/inventory/incident-2026-05-09-proxmox-nic.md`.

- The strongest evidence pointed to the onboard Broadcom BCM5762 NIC using the `tg3` driver.
- The host logs showed `NETDEV WATCHDOG`, `tg3` reset timeouts, `No firmware running`, and `nic0: Link is down`.
- `COMMAND001` was upgraded from kernel `6.17.2-1-pve` to `7.0.2-2-pve`, with `pve-firmware` upgraded to `3.18-3`.
- All active VMs were verified running after reboot.

## Operations Journal

On December 5, 2026, APP001, WEB001, and SQL001 were gracefully shut down and automatic startup was disabled. DNS001 stayed online and answered an authoritative query for `school.local` from Proxmox. The host reported 13.0 GiB of available RAM after shutdown.

The May 16, 2026 post-migration Proxmox resource resize is captured in `src/inventory/proxmox-resource-resize-2026-05-16.md`.

- Replacement `COMMAND001` hardware was confirmed as a Dell OptiPlex 7060 with an Intel Core i7-8700, 12 CPU threads, and 15 GiB reported memory.
- `APP001`, `WEB001`, and `SQL001` were resized and gracefully restarted in dependency order.
- Final active allocations are `APP001` 4 vCPU / 5 GB, `WEB001` 2 vCPU / 3 GB, `SQL001` 6 vCPU / 5 GB, and `DNS001` 1 vCPU / 1 GB.
- Proxmox reported no remaining pending VM resource changes after restart.

## Migration Runbooks

The planned replacement of the current `COMMAND001` Proxmox hardware is captured in `src/inventory/proxmox-host-replacement-runbook.md`.

- The target end state is for the new hardware to become `COMMAND001` at `192.168.1.110`.
- The runbook uses NAS-backed VM backup restore instead of temporary clustering because the old host has NIC instability.
- The restored VMs keep their existing IDs, hostnames, and IP addresses.

## Read-Only Probe Layer

The repository now includes a first local probe layer in PowerShell for safe, read-only checks:

- Direct Proxmox host inspection on `COMMAND001`
- Proxmox VM inventory via `APP001` and `/home/debian/bin/proxmoxctl`
- DNS service and zone inspection on `DNS001`
- PostgreSQL service inspection on `SQL001`
- UniFi gateway HTTPS reachability, site discovery, and device inventory via the official API-key flow

To use it:

1. Copy `src/integrations/config/local.example.psd1` to `src/integrations/config/local.psd1`.
2. Adjust usernames, addresses, or paths if the environment changes.
3. Run the probe scripts from `src/integrations/` as documented in `src/integrations/README.md`.

The Proxmox probes now support structured output with `-OutputFormat Json`, which makes them suitable for later Codex-driven automation and inventory comparison workflows.

The UniFi integration now targets the official Network API using the `X-API-KEY` request header and supports machine-readable JSON output for site and device discovery.
It also now includes broader read-only coverage for clients, interfaces, whole-site summaries, and a generic endpoint runner for additional official UniFi API paths.

## PostgreSQL Backups

The repository now also includes a workstation-driven PostgreSQL backup workflow for `SQL001`.

- It connects to `SQL001` over SSH.
- It runs `pg_dumpall --globals-only` plus per-database `pg_dump --format=custom`.
- It copies the backup artifacts to the configured target share.
- The default target is `X:\SQLBackup` on this workstation, which maps to the NAS share.
- Each run lands in a timestamped folder and writes a `manifest.json`.
- Old run folders are pruned based on `Backups.Postgres.RetentionDays` in `src/integrations/config/local.psd1`.
- The script should run in the same Windows user context that can already see the mapped backup drive.

Typical usage:

```powershell
powershell -ExecutionPolicy Bypass -File src\integrations\postgres\backup-to-share.ps1 -ShowPlanOnly
powershell -ExecutionPolicy Bypass -File src\integrations\postgres\backup-to-share.ps1
powershell -ExecutionPolicy Bypass -File src\integrations\postgres\run-scheduled-backup.ps1
```

Scheduled runs write local logs under `src\integrations\tmp\postgres-backup\`.
