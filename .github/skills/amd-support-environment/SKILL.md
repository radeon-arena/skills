---
name: amd-support-environment
description: 'Collect a minimal, sanitized AMD GPU support environment inventory. Use when hardware, OS, driver, runtime, or Python environment details are missing from a support request. Does not install software or diagnose the fault.'
---

# Collect an AMD GPU Support Environment

Community guidance using public sources, not an official AMD support service.

## Task and Inputs

Produce an environment inventory only. Ask which workload fails, the exact GPU/APU model, and whether the workload runs on native Linux, native Windows, WSL2, a VM, or a container. Do not collect unrelated machine details.

## Procedure

1. Record OS version, deployment context, and the first failing command. In WSL2 or containers, record both host and guest/image versions separately.
2. On native Linux, request `uname -r`, the OS name/version from `/etc/os-release`, and `lspci -nnk` entries for display/3D controllers only. On Windows, use:

   ```powershell
   Get-CimInstance Win32_VideoController |
     Select-Object Name, DriverVersion, Status
   ```

3. If already installed and applicable, request `amd-smi version` and the relevant GPU portion of `rocminfo`. Missing tools mean NOT COLLECTED, not hardware failure. Do not install tools to complete this inventory.
4. For Python workloads, use the same interpreter as the application: `python --version` and `python -m pip show torch`. Record the environment type; omit installation paths that reveal usernames. Do not import a package already known to crash.
5. Ask what changed before the symptom, then stop. Do not start installation or root-cause analysis as part of this task.

## Output

Return a table with: GPU/APU model; host OS; workload context; guest/image OS; kernel; driver; ROCm; framework; Python; symptom; first failing command; recent change. Label each value OBSERVED, USER-REPORTED, or UNKNOWN. Preserve uncertainty when device names are ambiguous.

## Safety

Read-only checks only. Do not request credentials, serial numbers, full environment dumps, or unredacted logs. Redact usernames, hostnames, public IPs, private paths, and customer data before presenting output. Never upload diagnostics automatically.

## Public References

- [ROCm installation and verification](https://rocm.docs.amd.com/en/latest/install/rocm.html)
- [AMD Driver and Support](https://www.amd.com/en/support/download/drivers.html)