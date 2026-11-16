---
name: amd-rocm-wsl-setup
description: 'Set up a release-documented AMD ROCm environment inside WSL2. Use for an initial WSL2 ROCm setup request. Excludes native Linux driver installation, Windows-native compute, framework installation, and general Windows graphics repair.'
---

# Set Up ROCm in WSL2

Community guidance using public sources, not an official AMD support service.

## Task and Preconditions

Obtain GPU/APU model, Windows build, Windows AMD driver version, WSL version, guest distribution/version, and target ROCm release. Confirm explicit WSL2 support and preview status in that release's public documentation. Stop if the combination cannot be verified.

## Procedure

1. Request `wsl --version` and `wsl --list --verbose` in Windows PowerShell. Redact distribution names if they identify a person or project. Confirm the target distribution uses WSL2, not WSL1.
2. Verify the host AMD driver against the WSL requirements. If a driver change is necessary, describe the exact official package and interruption risk; require separate consent before changing the host.
3. In the intended guest, check `/etc/os-release`, `uname -r`, and `ls -l /dev/dxg`. WSL GPU integration differs from native Linux: absence of `/dev/kfd` or a native PCI GPU entry is not itself failure. An absent `/dev/dxg` blocks this setup path.
4. Open the WSL installation section for the selected ROCm release. Present the exact guest user-space package commands, resolved source URL, and proposed changes. Do not copy native Linux DKMS installation steps into WSL.
5. Execute only after explicit consent. Do not replace the WSL kernel, install a guest kernel-mode GPU driver, disable Windows security features, or bypass package/TLS verification. WSL updates, restarts, and host reboots require separate consent.
6. Run the release-documented guest runtime check, such as `rocminfo` where supported, and confirm the intended GPU. Do not assume native-Linux monitoring, profiling, or debugging tools are supported. Stop before framework installation.

## Output

Report host driver, WSL/guest versions, selected ROCm release and support status, approved changes, runtime visibility, documented limitations, and pending restarts. Mark BLOCKED if integration or support prerequisites fail; distinguish installed from verified.

## Safety

Do not collect credentials, serials, full environment dumps, or unredacted logs. Redact personal identifiers and private paths. Do not upload diagnostics automatically.

## Public References

- [ROCm installation, including platform-specific paths](https://rocm.docs.amd.com/en/latest/install/rocm.html)
- [Compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)
- [Release status and limitations](https://rocm.docs.amd.com/en/latest/about/release-notes.html)