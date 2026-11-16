---
name: amd-rocm-linux-install
description: 'Install a documented ROCm runtime configuration on native Linux for a supported AMD GPU. Use for first-time ROCm setup or an explicitly requested runtime installation. Excludes WSL2, native Windows, framework installation, firmware updates, and source builds.'
---

# Install ROCm on Native Linux

Community guidance using public sources, not an official AMD support service.

## Task and Preconditions

Set up the ROCm runtime only. Obtain GPU model, distribution/version, kernel, existing driver/runtime versions, desired ROCm release, and whether this is a managed/shared system. Verify this exact combination against public release-specific requirements before proposing commands. Stop if support or system ownership is unresolved.

## Procedure

1. Inspect existing AMD packages and installation method using the distribution's read-only package queries. Identify an OEM-managed driver, existing working workloads, or mixed package repositories. Do not replace them automatically.
2. Select the matching distribution and release in the official installation guide. Record the resolved release-specific URL, package source, runtime scope, driver prerequisites, disk requirements, and reboot implications.
3. Present the exact installation commands and expected changes for consent. Explain whether the documented path changes only user-space packages or also the kernel driver. Never assume a DKMS driver replacement is necessary for an APU or inbox-driver configuration.
4. After explicit consent and any required administrator authorization, follow that documented path. If authentication is needed, the user enters secrets directly in their terminal. Stop on dependency, signature, or repository errors; do not disable certificate/package verification or mix releases.
5. Apply only the guide's documented device-access group setup when needed and approved; explain session renewal. Do not use world-writable device permissions. Reboots and service interruptions require separate consent.
6. Run the release's runtime verification, such as `rocminfo`, and check the intended GPU agent rather than just command exit status. Missing verification tools remain an incomplete check. Stop after runtime visibility; do not install PyTorch.

## Output

Record installed versions, source/release, approved changes, runtime GPU visibility, verification output summary, and any remaining reboot/session step. Distinguish INSTALLED AND VERIFIED, INSTALLED BUT UNVERIFIED, and BLOCKED. Include the documented removal/recovery path, but do not execute removals without separate approval.

## Safety

No BIOS, firmware, clocks, voltage, stress tests, arbitrary remote installer scripts, or security-policy changes. Do not disclose usernames, hostnames, credentials, serials, private paths, or unredacted logs. Never upload diagnostics automatically.

## Public References

- [ROCm installation](https://rocm.docs.amd.com/en/latest/install/rocm.html)
- [ROCm compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)
- [ROCm release notes](https://rocm.docs.amd.com/en/latest/about/release-notes.html)