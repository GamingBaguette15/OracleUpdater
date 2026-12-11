
Oracle ARM Instance Claimer (OpenClaw)

Automated GitHub Actions workflow that periodically attempts to provision an Always Free Ampere A1 ARM compute instance (VM.Standard.A1.Flex) in Oracle Cloud (us-ashburn-1) without keeping a local machine running.

Instance Specs

• Shape: VM.Standard.A1.Flex (1 OCPU, 6 GB RAM)
• OS: Canonical Ubuntu 24.04 (ARM64 / aarch64)
• Storage: 150 GB Boot Volume
• Network: Public IPv4 enabled across AD-1, AD-2, and AD-3

Setup

1. Keep this repository Private.
2. Add the following Repository Secrets under Settings -> Secrets and variables -> Actions:
	• OCI_CONFIG: Contents of the Oracle Cloud API configuration file preview.
	• OCI_KEY: Private .pem API signing key generated from your Oracle Cloud user profile.
3. The workflow runs automatically every 30 minutes via .github/workflows/claim.yml (or manually via Actions -> Run workflow) and automatically skips execution once an instance named OpenClaw exists.

Cleanup After Launch

Once the OpenClaw instance appears in Oracle Cloud -> Compute -> Instances:
1. Go to Actions -> Claim Oracle ARM Instance -> ... -> Disable workflow to stop further scheduled runs.
2. Delete any unused duplicate VCNs/subnets in Networking -> Virtual cloud networks if desired.
