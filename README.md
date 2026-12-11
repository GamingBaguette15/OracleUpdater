# Oracle ARM Instance Claimer (`OpenClaw`)

Automated GitHub Actions workflow that periodically attempts to provision an Always Free Ampere A1 ARM compute instance (`VM.Standard.A1.Flex`) in Oracle Cloud (`us-ashburn-1`) without keeping a local machine running.

## Instance Specs

| Setting | Value |
| :--- | :--- |
| **Display Name** | `OpenClaw` |
| **Shape** | `VM.Standard.A1.Flex` (`1 OCPU`, `6 GB RAM`) |
| **OS Image** | Canonical Ubuntu 24.04 (`aarch64`) |
| **Boot Volume** | `150 GB` |
| **Region / ADs** | `us-ashburn-1` (`AD-1`, `AD-2`, `AD-3`) |
| **Networking** | Public IPv4 enabled |

## Setup

1. Keep this repository **Private**.
2. Navigate to **Settings** → **Secrets and variables** → **Actions** and add the following repository secrets:
   - `OCI_CONFIG`: Contents of the Oracle Cloud API configuration file preview.
   - `OCI_KEY`: Private `.pem` API signing key generated from your Oracle Cloud user profile.
3. The workflow runs automatically every 30 minutes via `.github/workflows/claim.yml` (or can be triggered manually under **Actions** → **Run workflow**).

> **Note:** Built-in duplicate protection checks whether an active instance named `OpenClaw` already exists before attempting to launch, preventing duplicate VMs from being created.

## Post-Launch Cleanup

Once `OpenClaw` appears in **Oracle Cloud** → **Compute** → **Instances**:

1. Go to **Actions** → **Claim Oracle ARM Instance** → `...` → **Disable workflow** to stop further scheduled runs.
2. *(Optional)* Remove any unused duplicate VCNs/subnets under **Networking** → **Virtual cloud networks**.
# (originately a private repo but had to change to public for infinite action minutes)
