# PUBG Oracle on Microsoft Azure — CSE363 Azure Bonus

This repository is the **Azure bonus** submission (5 marks) for CSE363 Cloud Computing. It is separate from the main project ([xchan404/pubg-oracle](https://github.com/xchan404/pubg-oracle), AWS) and from the AI Agent & MCP bonus. As the announcement allows, it reuses the main project's application (FastAPI + PostgreSQL + Caddy in Docker Compose) and deploys it on Azure.

The work was done on 5 December 2026 in resource group `rg-pubg-oracle-azure` (Spain Central). This repository was split out on 10 December 2026 from branch `azure-bonus` of the main repository at commit `9cb97e9`; that branch is where the transcripts below were produced, so some of them name it.

## Deliverables

| Deliverable (announcement §6) | Where |
|---|---|
| Technical report (4–6 pages) | [`docs/azure-evidence/report.pdf`](docs/azure-evidence/report.pdf) (source [`report.html`](docs/azure-evidence/report.html)) |
| Architecture diagram | [`docs/azure-evidence/architecture-azure.png`](docs/azure-evidence/architecture-azure.png) (source `.svg`) |
| Screenshots | portal: [`docs/azure-evidence/screenshots/portal/`](docs/azure-evidence/screenshots/portal/INDEX.md); app: `docs/azure-evidence/screenshots/`; video frames: `artifacts/az_verify/` |
| Source code, Docker configuration | application code in this repo; [`Dockerfile`](Dockerfile), [`docker-compose.yml`](docker-compose.yml) + [`compose.azure.yaml`](compose.azure.yaml) |
| Azure CLI commands | [`scripts/azure/`](scripts/azure/) and [`docs/AZURE-CLI-COMMANDS.md`](docs/AZURE-CLI-COMMANDS.md) (purpose of each command) |
| Demo video (5–8 min) | [`artifacts/video/azure-demo.mp4`](artifacts/video/azure-demo.mp4) — 6 min 38 s; raw scene recordings in `artifacts/az_raw/` |
| Requirement-by-requirement audit | [`docs/AUDIT.md`](docs/AUDIT.md) |

## Requirements and evidence

| Area (marks) | What was built | Evidence |
|---|---|---|
| 1. VM & Docker (1) | Ubuntu 24.04 VM `Standard_B2als_v2`, Spain Central (choice explained in `PLAN.md`); app deployed with Docker Compose; reachable in a browser over HTTPS at `pubg-oracle-az.spaincentral.cloudapp.azure.com` | `docs/azure-evidence/step3/`, `screenshots/landing.png` |
| 2. Networking & security (1) | VNet with `snet-public` and `snet-private`; `nsg-public`: 80/443 from Internet, 22 only from the admin /32, explicit deny; `nsg-private`: 5432 only from `snet-public`, no Internet inbound; VNet/NSG vs VPC/SG explained | `step2/network.txt`, `COMPARISON.md` |
| 3. Storage, persistence & recovery (1) | Managed disk holding the PostgreSQL data; snapshot, simulated loss, restore from snapshot; Storage Account + Blob container; upload/download; SAS: read allowed, write refused, expired SAS refused | `step4/`, `step5/` |
| 4. RBAC & Azure CLI (1) | VM managed identity with *Storage Blob Data Contributor* scoped to the `backups` container only; allowed blob write vs denied key listing and resource-group read; `pg_dump` to Blob with the identity; many CLI operations across Compute, Network, Storage and Authorization | `step6/`, `docs/AZURE-CLI-COMMANDS.md` |
| 5. Comparative analysis (1) | AWS vs Azure for compute, networking, storage, IAM, pricing, ease of use — with observations from both deployments | `docs/azure-evidence/COMPARISON.md`, `COST.md`, report |

Index of every transcript: [`docs/azure-evidence/README.md`](docs/azure-evidence/README.md).

## Notes for the reader

- **SAS test, "GET without SAS: 409":** the storage account has anonymous access disabled, so Azure answers `409 PublicAccessNotPermitted` instead of `403` for an unauthenticated blob read. Either way the object is not readable without a SAS (`step5/sas.txt`).
- **Masked identifiers:** the managed identity's client ID and object ID are masked in the text transcripts. They still appear in `report.pdf` and in some screenshots; they are identifiers, not credentials. No keys, SAS tokens or passwords are in the repository (`docs/AUDIT.md`, secret scan).
- **Application documentation:** the app's own README is kept as [`docs/APP-README.md`](docs/APP-README.md) (it describes the AWS deployment of the main project).

## Reproduce

```bash
az login
LOC=spaincentral bash scripts/azure/01-network.sh
LOC=spaincentral SIZE=Standard_B2als_v2 IMAGE=Ubuntu2404 DNS=pubg-oracle-az bash scripts/azure/02-vm.sh
LOC=spaincentral bash scripts/azure/03-disk.sh create
# on the VM: bash scripts/azure/deploy-app.sh   (clones this repository)
LOC=spaincentral STG=<storage-account> bash scripts/azure/04-storage.sh
STG=<storage-account> bash scripts/azure/05-rbac.sh
STG=<storage-account> bash scripts/azure/06-storage-demo.sh
STG=<storage-account> bash scripts/azure/07-sas-demo.sh
LOC=spaincentral bash scripts/azure/08-snapshot-demo.sh
# on the VM: bash /tmp/09-rbac-proof.sh
bash scripts/azure/10-inventory.sh
```

## Cost and cleanup

The VM is deallocated between sessions (`step3/deallocate.txt`), but the managed disks, snapshot, public IP and storage account keep billing until removed. After grading:

```bash
bash scripts/azure/cleanup-azure.sh   # deletes resource group rg-pubg-oracle-azure (irreversible)
```

Prices and the running vs deallocated cost are in [`docs/azure-evidence/COST.md`](docs/azure-evidence/COST.md).

## AI assistance

AI coding assistants were used for scripting, evidence capture and documentation; every command result in `docs/azure-evidence/` is real output from the Azure subscription.
