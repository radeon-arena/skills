---
name: amd-gpu-detection-triage
description: 'Locate the first layer where an AMD GPU disappears from OS, ROCm runtime, or PyTorch visibility. Use when no GPU is detected or torch.cuda.is_available is false. Does not install software, repair containers, or diagnose library import errors.'
---

# Locate an AMD GPU Detection Failure

Community guidance using public sources, not an official AMD support service.

## Task and Inputs

Identify the first failing visibility boundary only. Obtain GPU model, platform/context, relevant versions, exact failing command, and whether PyTorch imports successfully. An import error belongs to library/package diagnosis, not this detection task.

## Procedure

1. Verify the exact configuration against the public matrix. Record unsupported, unlisted, preview, and unknown configurations separately; do not bypass the support boundary with architecture overrides.
2. Check OS visibility. On native Linux, inspect only the relevant `lspci -nnk` display/3D entries. On Windows, inspect `Win32_VideoController` name, driver version, and status. On WSL2, compare host GPU status with guest `/dev/dxg`; do not require a native PCI entry or `/dev/kfd`.
3. If the OS cannot see the device, stop. Record an OS/driver boundary failure without declaring hardware damage or changing framework packages.
4. On supported native Linux, inspect `ls -l /dev/kfd /dev/dri` and relevant group access without changing permissions. Compare with installed `rocminfo` GPU-agent output. Use the documented platform-specific runtime verification for Windows/WSL2. A missing tool means UNKNOWN, not a missing GPU.
5. If runtime visibility works and PyTorch imports, request from the application's interpreter:

   ```bash
   python -c 'import torch; print(torch.__version__); print(torch.version.hip); print(torch.cuda.is_available())'
   ```

6. If only the framework cannot see the device, compare its build and interpreter with the supported framework row. Ask whether a scheduler or `HIP_VISIBLE_DEVICES`, `ROCR_VISIBLE_DEVICES`, or `CUDA_VISIBLE_DEVICES` intentionally restricts visibility. Do not remove isolation on shared systems.
7. For container-only failures, record the host/container boundary and stop; container-access repair is a separate task. Do not run tensor operations to establish visibility.

## Output

Return OS, integration/device access, runtime, and framework visibility as PASS, FAIL, UNKNOWN, or NOT APPLICABLE. Identify the first demonstrated failing boundary, evidence, and one next diagnostic action. Successful visibility at one layer does not prove execution at the next.

## Safety

Read-only queries only. No driver replacement, permission widening, device-mask changes, firmware changes, or repeated crash reproduction. Redact group members, usernames, hostnames, credentials, serials, private paths, and customer data; never upload output automatically.

## Public References

- [Compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)
- [Platform-specific installation and verification](https://rocm.docs.amd.com/en/latest/install/rocm.html)