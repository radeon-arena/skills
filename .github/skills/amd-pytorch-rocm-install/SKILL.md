---
name: amd-pytorch-rocm-install
description: 'Install an officially documented prebuilt PyTorch ROCm package into an isolated Python environment. Use when a user explicitly wants PyTorch installation on an already supported and runtime-visible AMD GPU. Does not install drivers, build from source, or benchmark models.'
---

# Install Prebuilt PyTorch for ROCm

Community guidance using public sources, not an official AMD support service.

## Task and Preconditions

Obtain the exact GPU, execution platform, working driver/runtime versions, Python version, desired PyTorch version, and environment manager. Confirm runtime visibility and the platform-specific framework support row first. If runtime visibility is unknown or broken, stop before changing Python packages.

## Procedure

1. Open the official framework instructions linked from the ROCm installation guide. Select the matching release, GPU family, platform, Python ABI, and package source. If no prebuilt combination is documented, report that rather than silently switching to a source build or an unofficial wheel.
2. Inspect the active interpreter and existing package metadata with `python --version` and `python -m pip show torch`. Do not modify the application's current environment by default.
3. Propose a separate environment and the exact documented installation command, including the official package index and pinned versions where specified. Explain downloads, disk use, and dependency changes. Do not mix wheel instructions from different ROCm releases.
4. After consent, create or select the agreed isolated environment using the user's environment manager. Run its interpreter's `python -m pip`, not a potentially unrelated bare `pip`. Do not use global `sudo pip`, disable TLS checks, or install arbitrary third-party wheels.
5. Run `python -m pip check`, then an import-only check:

   ```bash
   python -c 'import torch; print(torch.__version__); print(torch.version.hip)'
   ```

6. Stop at package installation/import verification. An import succeeding is not proof of GPU execution. Do not automatically start a tensor test, download a model, or uninstall the previous environment.

## Output

Record the environment label without private paths, package versions/source, resolved public instruction URL, dependency/import result, and whether a separate GPU smoke test remains pending. If import fails, preserve the first error and stop retries.

## Safety

No driver/runtime/firmware changes or architecture overrides. Do not expose credentials embedded in package-index URLs, usernames, private paths, or unredacted tracebacks. Never upload diagnostics automatically.

## Public References

- [ROCm installation and linked framework instructions](https://rocm.docs.amd.com/en/latest/install/rocm.html)
- [Compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)