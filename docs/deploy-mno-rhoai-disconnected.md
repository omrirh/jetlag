# Disconnected OCP for RHOAI / llm-d Deployment on Performance Lab

This document describes how this Jetlag fork is adapted for deploying a **disconnected bare-metal OpenShift cluster on Performance Lab** to run **Red Hat OpenShift AI (RHOAI) with llm-d** as part of the OpenShift AI test suite.

> **Before reading this document**, familiarize yourself with the standard MNO deployment guide:
> [docs/deploy-mno.md](deploy-mno.md)
>
> This document only covers what is **specific to this use case**.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Vars Files](#vars-files)
- [RHOAI Image Automation](#rhoai-image-automation)
- [Node & Hardware Configuration](#node--hardware-configuration)
- [deploy\_rhoai\_bm.sh — End-to-End Entrypoint](#deploy_rhoai_bmsh--end-to-end-entrypoint)
  - [Usage](#usage)
  - [CLI Arguments](#cli-arguments)
  - [Steps](#steps)
  - [RHOAI install sequence (step 7c)](#rhoai-install-sequence-step-7c)
  - [Resume Logic](#resume-logic)
  - [Image Sync Tracking](#image-sync-tracking)
  - [Deployment Outputs](#deployment-outputs)
- [Handing off cluster access](#handing-off-cluster-access)
- [Known Limitations](#known-limitations)

---

## Architecture Overview

```
Performance Lab Allocation
│
├── Node 0 → Bastion host
│   ├── Assisted Installer (port 8080)
│   ├── Bastion registry (port 5000 — mirrors OCP + RHOAI operator images)
│   ├── Minio object store (ports 9000/9001)
│   ├── PyPI cache (port 9443)
│   ├── Git cache (ports 9080/9081)
│   └── NFS server (port 2049 — PersistentVolume backing for RHOAI)
│
├── Nodes 1–3 → OpenShift control-plane (masters)
│
└── Nodes 4+ → OpenShift workers (GPU-capable for llm-d)
```

The cluster is deployed **fully disconnected**: all OCP release images and RHOAI operator images are mirrored into the bastion registry before cluster installation begins. After Jetlag finishes, Jenkins installs RHOAI and runs the llm-d test suite.

Default DNS domain for Performance Lab: `rdu3.labs.perfscale.redhat.com`

---

## Prerequisites

Complete the standard [Bastion setup](bastion-setup.md) steps (clone repo, obtain pull-secret).

### FIPS mode

This deployment's vars template defaults to `enable_fips: true` in `all.yml`, which requires the bastion itself to be FIPS-enabled first. Run this once per fresh bastion, before your first deploy:

```bash
fips-mode-setup --enable && reboot
```

Set `enable_fips: false` in `all.yml` (or pass `--fips false`) if FIPS isn't needed for your deployment — either skips this entirely.

### QUADS API token

Performance Lab runs QUADS 3.x, which serves the allocation inventory (`/instack/<cloud>_ocpinventory.json`) only to authenticated users. Both `scripts/generate-nodes-override.py` (`--init` and `--refresh-nodes`) and Jetlag's `create-inventory` role download it, so without a token they fail with HTTP 401.

1. In a browser (on VPN), sign in with your Red Hat Google account (SSO) at <https://quads2.rdu3.labs.perfscale.redhat.com/auth/login>.
2. Open your profile page, <https://quads2.rdu3.labs.perfscale.redhat.com/auth/profile>, and create an API token. It starts with `qat_`; copy it right away.
3. Set it in `ansible/vars/all.yml` (gitignored):
   ```yaml
   quads_api_token: "qat_..."
   ```

**Who can download the inventory:** only the cloud **owner**, the cloud's **cc-users**, and QUADS **admins**. Any other authenticated user gets HTTP 403. Each person uses a token generated under their own account. To let a teammate run deployments against your cloud, have them added as a cc-user of the allocation, not handed your token. You can see the owner and cc-users at `https://quads2.rdu3.labs.perfscale.redhat.com/api/v3/assignments/active/<cloud>` (no auth needed).

Check the token from the bastion before running `--init`:

```bash
curl -sk -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer qat_..." \
  https://quads2.rdu3.labs.perfscale.redhat.com/instack/<cloud>_ocpinventory.json
# 200 = OK · 401 = token missing/invalid · 403 = your account is not owner/cc-user/admin of <cloud>
```

### Bastion storage

A full disconnected RHOAI mirror needs **~500 GB** in the bastion registry (`/opt/registry`) — more than the root filesystem on most lab bastion models — and the NFS PV exports (`/var/nfs`) grow further once RHOAI workloads run. The sample vars set `bastion_registry_disk: auto` and `bastion_nfs_disk: auto`, which makes `setup-bastion.yml` provision each onto the largest unused disk on the bastion (formatted XFS, mounted, persisted in fstab). The provisioning never writes to a disk that contains anything: only disks with no partitions, no filesystem signature, and nothing mounted are eligible, whether auto-selected or named explicitly (e.g. `bastion_registry_disk: /dev/nvme0n1`). To reuse a disk holding a disposable leftover filesystem, clear it manually first with `wipefs -a <device>`. Set the vars to `""` to skip provisioning — only advisable if the root filesystem has ≥600 GB free.

### Required credentials

| Credential | Used for | How to obtain |
|------------|----------|---------------|
| `pull-secret.txt` | Pulling from `registry.redhat.io` and `quay.io`; for a pre-GA RHOAI FBC also `registry.stage.redhat.io` (the `rhaii` vLLM serving images) | Download from [console.redhat.com/openshift/downloads](https://console.redhat.com/openshift/downloads), then add a `registry.stage.redhat.io` auth entry (Customer Portal stage credentials) |
| `quads_api_token` in `all.yml` | Downloading `<cloud>_ocpinventory.json` from QUADS 3+ (`generate-nodes-override.py` and `create-inventory`) — HTTP 401 without it | A `qat_…` token from your [QUADS profile page](https://quads2.rdu3.labs.perfscale.redhat.com/auth/profile) — see [QUADS API token](#quads-api-token) |
| `GITLAB_TOKEN` env var | Cloning `disconnected-imageset` and `disconnected-s3` repos at deploy time | Internal GitLab token with read access |
| `quay.io/rhoai` access | RHOAI FBC fragment image | Private registry — requires a RHOAI-specific token; contact the RHOAI team |
| AWS credentials | S3 → Minio mirroring (`--s3-mirror-config`) | AWS IAM credentials with S3 read access |

### `credentials.env`

Create this file from the shipped example before running `deploy_rhoai_bm.sh`:

```bash
cp credentials.env.example credentials.env
# Edit credentials.env and fill in the values for your environment
```

`credentials.env` is **gitignored** and must never be committed. `deploy_rhoai_bm.sh` sources it automatically at startup so credentials are never passed as CLI flags or written to shell history.

| Variable | Required for |
|----------|-------------|
| `GITLAB_TOKEN` | Cloning internal GitLab repos (`disconnected-imageset`, `disconnected-s3`) |
| `AWS_ACCESS_KEY_ID` | S3 → Minio mirroring (`--s3-mirror-config`) |
| `AWS_SECRET_ACCESS_KEY` | S3 → Minio mirroring (`--s3-mirror-config`) |
| `AWS_S3_URL` | S3 source endpoint (default: `https://s3.amazonaws.com`) |
| `GIT_COMMITTER_NAME` / `GIT_COMMITTER_EMAIL` | Optional. Applied by `bootstrap.sh` via `git config --local` (once, only if not already set) so commits made from this bastion attribute to a real identity instead of the auto-detected `root@<bastion-hostname>`. |

---

## Quick Start

```bash
# 1. Clone the repo and place your pull secret
git clone <this-repo> jetlag && cd jetlag
cp /path/to/pull-secret.txt .

# 2. Create the vars file from the RHOAI-specific template
cp ansible/vars/all.rhoai-disconnected-bm.sample.yml ansible/vars/all.yml
# Edit all.yml: set lab_cloud (e.g. cloud02), worker_node_count, and quads_api_token
# (see "QUADS API token" under Prerequisites)

# 3. First-time hardware detection (generates hw-config.yml and nodes-override.json)
python3 scripts/generate-nodes-override.py --init --cloud <cloud-id>

# 4. Deploy
# Credentials are read from credentials.env — no env-var export needed at the shell
./deploy_rhoai_bm.sh <cloud-id> \
  --ocp-version latest-4.19 \
  --ocp-build ga \
  --rhoai-fbc-image quay.io/rhoai/rhoai-fbc-fragment@sha256:<digest>
```

---

## Vars Files

### `ansible/vars/all.yml` (gitignored — create from sample)

Contains infra-level params: lab type, cloud allocation, cluster topology, OCP version, and registry flags. It is **not tracked in git** because it holds environment-specific values.

Create it from the pre-filled RHOAI template:

```bash
cp ansible/vars/all.rhoai-disconnected-bm.sample.yml ansible/vars/all.yml
```

Then fill in the three required fields:

| Field | Description |
|-------|-------------|
| `lab_cloud` | Cloud allocation ID, e.g. `cloud02` |
| `worker_node_count` | Number of bare metal worker nodes, e.g. `3` |
| `quads_api_token` | Your QUADS 3.x API token (`qat_…`) — see [QUADS API token](#quads-api-token) |

Key settings already pre-filled in the template:

| Setting | Value | Reason |
|---------|-------|--------|
| `lab` | `performancelab` | Target lab |
| `cluster_type` | `mno` | Multi-node OpenShift |
| `setup_bastion_registry` | `true` | Required for disconnected mirroring |
| `use_bastion_registry` | `true` | Routes cluster image pulls through bastion |
| `setup_bastion_rhoai_services` | `true` | Enables Minio, PyPI cache, Git cache |
| `setup_bastion_nfs` | `true` | NFS server on bastion for RHOAI PersistentVolumes (80 × 100 GB exports under `/var/nfs/`); enabled by default since no ODF or local-storage backend is assumed in the disconnected flow |

### `ansible/vars/sync-ocp-release.yml` (gitignored — create manually)

Specifies the OCP release images to mirror to the bastion registry. See [tips-and-vars.md](tips-and-vars.md) for version string formats. The `--ocp-version` and `--ocp-build` flags in `deploy_rhoai_bm.sh` patch this file at runtime.

### `ansible/vars/sync-operator-index.yml` (gitignored — generated at deploy time)

Specifies RHOAI operator and dependency images to mirror. This file is **generated and patched at deploy time** by `deploy_rhoai_bm.sh` when `--rhoai-fbc-image` is provided — do not edit it manually between runs.

The starting template is `ansible/vars/sync-operator-index.sample.yml`, which ships pre-configured with three catalog sources:

| Catalog | `target_catalog` in bastion | `CatalogSource` name | Purpose |
|---------|-----------------------------|----------------------|---------|
| `quay.io/rhoai/rhoai-fbc-fragment@sha256:…` | `rhoai/rhoai-operator-index` | *(per-cluster)* | RHOAI operator |
| `registry.redhat.io/redhat/redhat-operator-index:v4.19` | `redhat/redhat-operator-index` | `redhat-operators` | RHOAI dependencies (ServiceMesh 3.x, Pipelines, NFD, etc.) |
| `registry.redhat.io/redhat/community-operator-index:v4.19` | `redhat/community-operator-index` | `community-operators` | MariaDB |

> **Why `catalog_source_name: redhat-operators`?** The RHOAI operator continuously reconciles its dependency subscriptions (e.g. `servicemeshoperator3`) and hardcodes `source: redhat-operators`. Any deviation reverts on the next reconcile cycle. The CatalogSource must carry that exact name.

> **Why `minVersion: 3.1.0` for `servicemeshoperator3`?** The RHOAI operator sets `startingCSV: servicemeshoperator3.v3.1.0` in its managed subscription. Mirroring only newer versions causes `ConstraintsNotSatisfiable`.

---

## RHOAI Image Automation

Passing `--rhoai-fbc-image` to `deploy_rhoai_bm.sh` triggers the full disconnected-imageset automation pipeline:

1. **Clone `disconnected-imageset`** — authenticated via `GITLAB_TOKEN` env var. Use `--imageset-repo <url>` to override the default internal GitLab URL.
2. **Pin catalog digests** — `catalogs_to_sync[].catalog` fields in `sync-operator-index.yml` are updated with `@sha256:` digests from `disconnected-imageset/resources/ocp-digests.yaml`, ensuring exact reproducibility.
3. **Merge `additional_images`** — images from the following disconnected-imageset directories are merged into `sync-operator-index.yml`:
   - `imagesets/v2/rhoai-ci/` — RHOAI CI infrastructure images
   - `imagesets/v2/rhoai-<version>/` — workbench and framework images for the specific RHOAI release
   - `imagesets/v2/dependent-operators/` — operator bundle images
   - `imagesets/v2/custom-images/` — custom/test images
4. **Set `operator_index_tag`** — derived from `--ocp-version` (e.g. `latest-4.19` → `v4.19`) so the tag filter for CatalogSource generation matches the mirrored content. `operator_index_name` and `operator_index_tag` are also copied into `all.yml`, because step 6 (`mno-deploy.yml`) loads only `all.yml`. Without that, `mno-post-cluster-install` falls back to the role default `v4.19` and looks for `idms-oc-mirror-v4.19.yaml` and CatalogSource names that were never generated.
5. **Enable `sync_rhoai_registries_conf`** — writes `/etc/containers/registries.conf.d/rhoai.conf` on the bastion so `oc-mirror` resolves `registry.redhat.io/rhoai → quay.io/rhoai` and `registry.redhat.io/rhaii{,-early-access,-fast} → registry.stage.redhat.io/…` (same mapping as the imageset repo's `rhoai-ci/registries.conf`). The redirect falls back to production when an image is not on stage.

---

## Node & Hardware Configuration

Performance Lab allocations do not guarantee consistent node ordering. GPU nodes (intended as workers) may appear early in the QUADS allocation JSON, displacing control-plane nodes. Hardware interventions (NIC firmware updates, re-cabling) can silently change MAC addresses.

Both problems are handled by a script-driven override mechanism.

### `ansible/vars/hw-config.yml`

Auto-generated by `--init`. Declares the hardware profile of the allocation:

```yaml
bmc_user: quads
bmc_password: xxxx

hw_role_hint:
  r740xd: controlplane   # nodes of this model → control-plane
  r750: worker           # nodes of this model → worker

hw_bastion_model: r740xd  # first node of this model → bastion

hw_controlplane_adapter:
  r740xd: NIC.Integrated.1  # auto-detected by --init; update only if cabling changes
  r750: NIC.Slot.3
```

### `scripts/generate-nodes-override.py`

Reads `hw-config.yml`, queries QUADS for the current allocation, then queries each node's iDRAC via Redfish for live MAC addresses. Writes a correctly ordered `nodes-override.json`:

| Position | Role |
|----------|------|
| `nodes[0]` | Bastion |
| `nodes[1–3]` | Control-plane (masters) |
| `nodes[4+]` | Workers |

### First-time setup

```bash
python3 scripts/generate-nodes-override.py --init --cloud <cloud-id>
```

Queries QUADS and Redfish to auto-populate `hw-config.yml`. Review before running `deploy_rhoai_bm.sh`.

### Deployment after hardware changes

```bash
./deploy_rhoai_bm.sh <cloud-id> --refresh-nodes
```

Re-queries Redfish for current MACs and rewrites `nodes-override.json` before the inventory step.

---

## `deploy_rhoai_bm.sh` — End-to-End Entrypoint

`deploy_rhoai_bm.sh` is the single entrypoint for Jenkins/CI automation. It runs all deployment steps in sequence and patches vars files at runtime based on CLI arguments. Helper functions are in `deploy_rhoai_bm_utils.sh` (sourced automatically — do not execute it directly).

### Usage

```bash
./deploy_rhoai_bm.sh <cloud-id> [OPTIONS]

# Minimal (vars already configured):
./deploy_rhoai_bm.sh cloud02

# Full RHOAI disconnected deployment (credentials read from credentials.env):
./deploy_rhoai_bm.sh cloud02 \
  --ocp-version latest-4.19 \
  --ocp-build ga \
  --rhoai-fbc-image quay.io/rhoai/rhoai-fbc-fragment@sha256:<digest> \
  --rhoai-channel beta \
  --rhoai-update-channel beta \
  --gpu-operator nvidia \
  --add-custom-ca-bundles

# Resume after interruption:
./deploy_rhoai_bm.sh cloud02 --resume
```

### CLI Arguments

**Core deployment flags**

| Argument | Description |
|----------|-------------|
| `<cloud-id>` | *(required)* Performance Lab cloud allocation ID, e.g. `cloud02` |
| `--ocp-version VERSION` | OCP version string (e.g. `latest-4.19`, `4.19.1`). Patches `all.yml` and `sync-ocp-release.yml`. Also derives `operator_index_tag` for CatalogSource tag filtering. |
| `--ocp-build BUILD` | OCP build type: `ga`, `dev`, or `ci`. Patches `all.yml`. |
| `--fips true\|false` | Explicitly set `enable_fips` in `all.yml` (RHOAI disconnected BM sample defaults to `true`). When true, preflight-checks that the bastion's own kernel is already FIPS-enabled and fails immediately if not — see [FIPS mode](#fips-mode). |
| `--rhoai-catalog URL` | RHOAI FBC fragment catalog URL (digest-pinned). Normally derived automatically from `--rhoai-fbc-image`; set explicitly to override. |
| `--rhoai-fbc-image URL` | RHOAI FBC image digest (e.g. `quay.io/rhoai/rhoai-fbc-fragment@sha256:…`). Triggers the full disconnected-imageset automation: catalog digest pinning, `additional_images` merge, `operator_index_tag` derivation, and `sync_rhoai_registries_conf`. Requires `GITLAB_TOKEN` in `credentials.env`. |
| `--rhoai-channel CHANNEL` | Mirror-side channel (e.g. `stable-3.4`, `beta`). Patches `sync-operator-index.yml` so oc-mirror pulls the correct channel's operator bundles from the FBC catalog into the bastion registry (step 5). **Not** the install-time subscription channel — see `--rhoai-update-channel`. |
| `--rhoai-version VERSION` | RHOAI operator version (e.g. `3.4.0-ea.2`). |
| `--imageset-repo URL` | Override the disconnected-imageset Git URL (default: internal GitLab). |
| `--cluster-name NAME` | OCP cluster name (default: `llmd`). Sets the DNS subdomain and `CLUSTER_APPS_DOMAIN`. Override when multiple clusters share a lab domain. |
| `--nodes-override FILE` | Use a specific `ocpinventory.json`; skips Redfish node refresh. |
| `--refresh-nodes` | Refresh `nodes-override.json` from QUADS + Redfish before deployment. |
| `--resume` | Auto-detect completed steps and skip them. |

**Post-install flags (steps 7a-7d — run after cluster is up)**

| Argument | Description |
|----------|-------------|
| `--gpu-operator nvidia` | *(step 7b)* Install NFD + NVIDIA GPU operator via `ods-ci/gpu_deploy.sh`. Requires the `nvidia-operator` imageset to be mirrored (pass alongside `--rhoai-fbc-image`). |
| `--s3-mirror-config CONFIG[,CONFIG…]` | *(step 7a)* Mirror one or more AWS S3 bucket configs into bastion Minio. CONFIG is the basename of a file under `disconnected-s3/configs/`. Requires `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `credentials.env`. |
| `--s3-repo URL` | `disconnected-s3` Git URL — required when `--s3-mirror-config` is set (no default): `https://gitlab.cee.redhat.com/ods/disconnected-s3.git`. |
| `--rhoai-update-channel CHANNEL` | *(step 7c)* Install-side OLM subscription channel (e.g. `stable-3.4`, `beta`). Passed to `./install-operator.sh rhods-operator <channel>` inside olminstall. Also **triggers** step 7c — omitting this flag skips RHOAI installation entirely even if the mirror is complete. Typically matches `--rhoai-channel`. Use alone with `--resume` to install RHOAI on a cluster whose mirror is already done: `./deploy_rhoai_bm.sh <cloud> --resume --rhoai-update-channel stable-3.4`. |
| `--rhoai-catalog-source NAME` | CatalogSource name for RHOAI subscription (default: `rhoai-catalog-dev`). |
| `--olminstall-repo URL` | Override the `olminstall` Git URL (default: internal GitLab; the repo is public and cloned with `http.sslVerify=false`). |
| `--add-custom-ca-bundles` | *(step 7d)* Append bastion service CA certs (registry, Minio, PyPI cache, Git cache) to `default-dsci` `spec.trustedCABundle.customCABundle`. Requires RHOAI to be installed (step 7c). |
| `--enable-observability-stack` | *(step 7c)* Also install `cluster-observability-operator`, `opentelemetry-operator` and `tempo-operator` before RHOAI, matching Jenkins `ENABLE_NEW_OBSERVABILITY_STACK` (set by the RHOAI v3 nightly). Off by default. The Red Hat Build of Agent Sandbox operator (needed by OpenShell) is always installed. |
| `--cleanup-rhoai` | Runs `olminstall cleanup.sh -t operator` before step 10. Use when redeploying a different RHOAI version on a cluster that already has one installed. |
| `--skip-image-repair` | Skips the preflight registry blob repair scan (steps 9-10). Use when re-deploying a different RHOAI version on the same cluster. |

### Steps

| Step | Description |
|------|-------------|
| 1 | Bootstrap Ansible virtual environment |
| 1b | *(opt)* Refresh `nodes-override.json` from QUADS + Redfish (`--refresh-nodes`) |
| 2 | Patch vars files (`all.yml`, `sync-operator-index.yml`), generate Ansible inventory |
| 3 | Setup bastion (registry, DNS, Assisted Installer, Minio/PyPI/Git cache, NFS) |
| 4 | Sync OCP release images to bastion registry |
| 5 | Sync operator index + additional images to bastion registry via `oc-mirror` |
| 6 | Deploy MNO cluster via Assisted Installer |
| post | Apply IDMS/ITMS/CatalogSource manifests from `oc-mirror` working-dir; create `rhoai-catalog-dev` CatalogSource alias; wait for MachineConfigPool rollout; write registry CA manifests and `cluster-info.env` to `/root/mno/` |
| 7a | *(opt)* Mirror AWS S3 buckets → bastion Minio (`--s3-mirror-config`) |
| 7b | *(opt)* Install NFD + NVIDIA GPU operator (`--gpu-operator nvidia`) |
| 7c | *(opt)* Install full RHOAI 3.x stack via olminstall (`--rhoai-update-channel`) |
| 7d | *(opt)* Append bastion CA certs to DSCI `spec.trustedCABundle` (`--add-custom-ca-bundles`) |

### RHOAI install sequence (step 7c)

Step 7c runs `install_rhoai()` in `deploy_rhoai_bm_utils.sh`. Its operator list is a **hand-copied translation** of `installRHOAI()` (the RHOAI 3 branch) in the Jenkins shared library, `gitlab.cee.redhat.com/ods/jenkins`, file `vars/disconnectedCluster.groovy`. Each step runs olminstall's own scripts, and olminstall is cloned fresh on every run, so script *content* stays current. The *list and order* of steps do not: when Jenkins adds an operator, we have to add it here by hand.

If we miss one, nothing fails at deploy time; the e2e tests that need it fail later. Example: on cloud39 (2026-12) `agent-sandbox-operator` was missing, `agents.x-k8s.io` was not served, and the OpenShell / Agent Ops suite failed its preflight.

Last compared against groovy `e8b2cd9` (2026-12-10):

| Jenkins pipeline | Ours | Status |
|---|---|---|
| servicemesh3 → kueue → LWS → jobset → RHCL → cert-manager | same order (kueue on the channel step 5 mirrored) | aligned |
| `agent-sandbox-operator` (Red Hat Build of Agent Sandbox, needed by OpenShell; RHAI-57186), right after cert-manager | same | aligned (added 2026-12-16) |
| `configure-disconnected-rhcl`, `configure-maas-gateway`, `configure-llmd-gateway`, `configure-maas-postgres` | same | aligned |
| Observability stack (cluster-observability, opentelemetry, tempo), only when `ENABLE_NEW_OBSERVABILITY_STACK` is set (the RHOAI v3 nightly sets it) | only with `--enable-observability-stack` (off by default) | aligned (opt-in, added 2026-12-16) |
| CMA → rhods → `create-dsc` → `create-route` (if no dashboard route) → mariadb | same (`create-route.sh \|\| true` has the same effect) | aligned |

**Before a new deployment campaign**, compare the `sh "./..."` lines of the current `installRHOAI()` with this table and with `install_rhoai()`. For any new operator, also check that it is mirrored: the step-5 package list comes from the `disconnected-imageset` repo (`imagesets/v2/dependent-operators/isc-v4.XX.yaml.template`). An operator that is not mirrored does not error; its Subscription waits on "Waiting for installPlan" until olminstall gives up.

To add a missing operator to an existing cluster without a full re-run:

```bash
cd /tmp/olminstall   # cloned by step 7c
export KUBECONFIG=/root/mno/kubeconfig MIRROR_REGISTRY="$(hostname -f):5000"
export PATH="/usr/local/bin:$PATH"   # Go yq first; olminstall needs it
./install-operator.sh <operator-name>  # e.g. agent-sandbox-operator
```

### Resume Logic

With `--resume`, each step is skipped if its completion condition is already met:

| Step | Skip condition |
|------|---------------|
| 1 — Bootstrap venv | `.ansible/bin/activate` exists |
| 2 — Prepare vars + inventory | `ansible/inventory/${CLOUD_ID}.local` exists |
| 3 — Setup bastion | Bastion registry (port 5000) AND Assisted Installer API (port 8090) both responding |
| 4 — Sync OCP release | `.sync-ocp-done` marker present |
| 5 — Sync operator index | `.sync-operators-done` marker present |
| 6 — Deploy cluster | `/root/mno/kubeconfig` exists |
| post (script step 7) — Mirror manifests | `idms-operator-0` ImageDigestMirrorSet exists, **and**, when `--rhoai-update-channel` or `--rhoai-fbc-image` is set, the `rhoai-catalog-dev` CatalogSource exists in `openshift-marketplace`. Step 6's post-install also applies the IDMS, so checking the IDMS alone would skip this step and never create the CatalogSource alias. Step 7c would then fail with `installPlan with csv 'rhods-operator' was not found`. |
| 7a — S3 mirror | Always re-runs when flag is set (S3 sync is idempotent) |
| 7b — GPU operator | `oc get csv -A` shows a `gpu-operator.*Succeeded` CSV |
| 7c — RHOAI install | `oc get csv -n redhat-ods-operator` shows `rhods-operator.*Succeeded` |
| 7d — CA bundles | `default-dsci` `spec.trustedCABundle.customCABundle` is non-empty |

### Image Sync Tracking

After each sync step, `deploy_rhoai_bm.sh` prints a grouped error summary parsed from the Ansible log:

```
  --- Operator index image sync summary ---
  Error type             Count
  ----------             -----
  manifest-unknown       82
  unauthorized           11
  Full log: ./deploy-logs/cloud02-sync-operators-20250415-120000.log
```

Full logs are written to `./deploy-logs/` with a timestamped filename.

---

### Deployment Outputs

After a successful run the following artifacts are written to `/root/mno/` on the bastion:

| Artifact | Path | Description |
|----------|------|-------------|
| Kubeconfig | `/root/mno/kubeconfig` | Original cluster admin kubeconfig (`system:admin`, client-certificate auth, internal API URL). **Never patched** — this is what Jetlag's own post-install steps and local QE cluster administration on the bastion use. Non-expiring (client-cert, not a token). |
| Jenkins kubeconfig | `/root/mno/jenkins-kubeconfig` | Derived copy for external (Jenkins) consumption. `server:` is patched to `https://<bastion-fqdn>:6443` with `insecure-skip-tls-verify: true`, and the user's client-cert auth is replaced with a bearer token (`kube:admin`, minted via an internal API login at deploy time). Regenerated on every `deploy_rhoai_bm.sh` run/resume, so the token never outlives a single pass. |
| kubeadmin password | `/root/mno/kubeadmin-password` | Plaintext cluster admin password. Needed alongside the kubeconfigs for any browser-driven console login (see [Handing off cluster access](#handing-off-cluster-access)) — a bearer token cannot be typed into a login form. |
| Cluster info | `/root/mno/cluster-info.env` | Machine-readable env file — stable interface for Jenkins and other consumers. |
| Registry CA ConfigMap | `/root/mno/registry-ca-configmap.yaml` | OCP manifest to trust the bastion self-signed registry CA. Apply with `oc apply -f`. |
| Image config patch | `/root/mno/image-config-patch.yaml` | Patch for `image.config.openshift.io/cluster` that references the CA ConfigMap. Apply with `oc patch --patch-file`. |

**`cluster-info.env` schema:**

```bash
CLUSTER_API_URL=https://<bastion-fqdn>:6443         # externally reachable API endpoint (via HAProxy)
CLUSTER_APPS_DOMAIN=apps.<cluster>.<base_dns>        # wildcard app route domain
BASTION_FQDN=<bastion-fqdn>                         # bastion hostname (publicly resolvable)
KUBECONFIG_PATH=/root/mno/kubeconfig                 # original cluster admin kubeconfig (system:admin, never patched)
JENKINS_KUBECONFIG_PATH=/root/mno/jenkins-kubeconfig # bastion-FQDN + bearer-token kubeconfig for Jenkins
KUBEADMIN_PASSWORD_PATH=/root/mno/kubeadmin-password
SQUID_HTTP_PROXY=http://<bastion-fqdn>:3128          # Squid forward proxy for app-route resolution
SQUID_HTTPS_PROXY=http://<bastion-fqdn>:3128         # same proxy for HTTPS CONNECT tunneling
RHOAI_FBC_IMAGE=<image@digest>                       # FBC image used at deploy time (empty if not provided)
```

External consumers read `CLUSTER_APPS_DOMAIN` to construct app route URLs. `CLUSTER_API_URL` is the externally reachable API endpoint via HAProxy — no direct cluster network access is required. Jenkins sets `HTTPS_PROXY=${SQUID_HTTPS_PROXY}` so pod agents can resolve `*.apps.*` routes through the bastion's local dnsmasq.

---

## Handing off cluster access

Once a deployment finishes, cluster access is typically shared with QE/test-team members who are not on the bastion and need to reach it from their own machines or from Jenkins. Two access patterns:

### CLI / API access (`oc`, ods-ci, quality-gate automation)

Use `/root/mno/jenkins-kubeconfig` (or `/root/mno/kubeconfig` for `system:admin` access on the bastion itself) directly — no `/etc/hosts` changes needed, since its `server:` already points at the bastion FQDN and the bearer token authenticates straight to the API server.

### Browser / console access (OCP console, RHOAI dashboard, monitoring UI)

Routes on the apps domain (`*.apps.<cluster>.<base_dns_name>`) are only resolvable from inside the lab network or through the bastion's Squid proxy — a plain client machine's DNS won't have them. For ad hoc/manual access, add the bastion's lab-network IP to `/etc/hosts` for each route in use:

```
<bastion-lab-ip>    api.<cluster>.<base_dns_name>
<bastion-lab-ip>    console-openshift-console.apps.<cluster>.<base_dns_name>
<bastion-lab-ip>    oauth-openshift.apps.<cluster>.<base_dns_name>
<bastion-lab-ip>    rhods-dashboard-redhat-ods-applications.apps.<cluster>.<base_dns_name>
<bastion-lab-ip>    <custom-rhoai-route>.apps.<cluster>.<base_dns_name>   # if a shorter custom Route alias was created for the RHOAI dashboard
<bastion-lab-ip>    grafana-openshift-monitoring.apps.<cluster>.<base_dns_name>
<bastion-lab-ip>    thanos-querier-openshift-monitoring.apps.<cluster>.<base_dns_name>
<bastion-lab-ip>    prometheus-k8s-openshift-monitoring.apps.<cluster>.<base_dns_name>
<bastion-lab-ip>    alertmanager-main-openshift-monitoring.apps.<cluster>.<base_dns_name>
```

The `api.<cluster>.<base_dns_name>` entry lets the original `/root/mno/kubeconfig` (`system:admin`, `server: https://api.<cluster>.<base_dns_name>:6443`) be used as-is from a local machine on the lab network, without needing the bastion-FQDN-rewritten `jenkins-kubeconfig`.

Login to these UIs uses the real `kubeadmin` username/password from `/root/mno/kubeadmin-password` (a bearer token cannot be typed into a login form) — or, for Jenkins-driven quality-gate runs, whatever dedicated htpasswd identity (e.g. `htpasswd-cluster-admin`) the Jenkins/RHOAI test pipeline itself provisions for that purpose; provisioning that IDP is outside Jetlag's scope.

To view Assisted Installer install details/credentials from a local browser without exposing the port externally, tunnel it over SSH:

```bash
ssh -L 8080:localhost:8080 root@<bastion-fqdn>
# then browse to http://localhost:8080
```

---

## Known Limitations

1. **`servicemeshoperator3.v3.1.0` must be in the mirrored catalog** — RHOAI operator hardcodes `startingCSV: servicemeshoperator3.v3.1.0` in its managed subscription and reverts any manual changes. The `sync-operator-index.sample.yml` includes `minVersion: 3.1.0` to ensure the v3.1.0 bundle is mirrored. If GatewayConfig is not ready after install, confirm `servicemeshoperator3` CSV is `Succeeded` in the `openshift-operators` namespace.

2. **Node ordering in allocation** — GPU nodes intended as workers may appear early in the QUADS allocation JSON. Use `--refresh-nodes` or the manual override flow described in [Node & Hardware Configuration](#node--hardware-configuration).

3. **Pre-GA `rhaii` images need stage registry credentials** — A pre-GA RHOAI FBC references `registry.redhat.io/rhaii/*` images (`vllm-{cuda,rocm,gaudi,spyre,cpu}-rhel9`, `vllm-omni-cuda-rhel9`, `model-opt-cuda-rhel9`) that are only published on `registry.stage.redhat.io/rhaii` until GA. On production they return `manifest unknown`. These are the serving images that `LLMInferenceService`/KServe deploys (through the `kserve-parameters` ConfigMap), so they **are** required for model serving. The redirect is written by `sync_rhoai_registries_conf` (step 5). The credentials must be in `pull-secret.txt` **before step 3**, which builds `/opt/registry/pull-secret-bastion.txt` from it; on a `--resume` past step 3, add the entry to that file as well. Without the credentials step 5 fails on these images. Do not add them to `allowed_mirror_failure_patterns`.

4. **MinIO images come from Chainguard** — `quay.io/minio/minio` and `quay.io/minio/mc` return `unauthorized` for every tag. The bastion now uses `cgr.dev/chainguard/minio` (`minio_image`) and `cgr.dev/chainguard/minio-client` (`minio_client_image`). The Chainguard MinIO server runs as UID 65532 by default, so the `minio` container is started with `user: "0"` to keep the root-owned `/opt/minio` bind mounts writable. The separate upstream `bastion-minio` role ([bastion-minio.md](bastion-minio.md)) still uses its own pinned `quay.io/minio/minio` tag.
