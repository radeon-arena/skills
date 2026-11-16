---
name: amd-pytorch-rocm-smoke-test
description: 'Verify an existing PyTorch ROCm installation with one tiny GPU tensor operation. Use to confirm actual AMD GPU execution, not just package import. Does not install packages, benchmark performance, stress hardware, or diagnose a full model.'
---

# Verify PyTorch ROCm GPU Execution

Community guidance using public sources, not an official AMD support service.

## Task and Preconditions

Use the same Python environment as the workload. Obtain consent for a tiny GPU allocation and operation. If imports already crash, the GPU repeatedly resets, or the machine is unstable, skip the test and preserve the existing failure instead. On a shared system, obtain authorization for the selected GPU and respect scheduler/device isolation.

## Procedure

1. Ask which GPU is intended. In a multi-GPU environment, do not assume logical device zero maps to the user's physical device; establish the mapping or use the user's already isolated allocation.
2. For the agreed allocation, run once:

   ```bash
   python - <<'PY'
   import torch
   print("torch:", torch.__version__)
   print("HIP runtime:", torch.version.hip)
   available = torch.cuda.is_available()
   print("GPU available:", available)
   if torch.version.hip is None:
       raise SystemExit("FAIL: this is not a ROCm PyTorch build")
   if not available:
       raise SystemExit("FAIL: no GPU available to PyTorch")
   print("device:", torch.cuda.get_device_name(0))
   values = torch.ones(8, device="cuda:0")
   result = (values + 1).sum().item()
   torch.cuda.synchronize()
   print("result:", result)
   if result != 16.0:
       raise SystemExit("FAIL: unexpected tensor result")
   print("PASS: minimal ROCm tensor execution")
   PY
   ```

3. Explain that ROCm PyTorch uses the `torch.cuda` API too. A CUDA namespace alone does not identify the backend; the HIP build value matters.
4. Stop after the result or first failure. Do not expand tensor sizes, loop retries, download models, change packages, or claim performance validation.

## Output

Report PASS, FAIL, or SKIPPED with interpreter environment label, PyTorch/HIP values, selected device, numeric result, and first sanitized error. PASS covers only this operation, not model correctness, sustained stability, all GPUs, or throughput.

## Safety

No administrator access required. Redact usernames, hostnames, credentials, private paths, and personal data from tracebacks. Do not upload output automatically.

## Public References

- [ROCm installation and framework guidance](https://rocm.docs.amd.com/en/latest/install/rocm.html)
- [Supported combinations](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)