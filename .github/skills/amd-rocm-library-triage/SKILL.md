---
name: amd-rocm-library-triage
description: 'Diagnose ROCm or PyTorch import failures involving missing shared libraries, undefined symbols, or incompatible package binaries. Use for libamdhip64, libhip, ImportError, or symbol-resolution errors. Does not install packages or handle a successfully imported framework with no visible GPU.'
---

# Diagnose a ROCm Library Load Failure

Community guidance using public sources, not an official AMD support service.

## Task and Inputs

Obtain the first complete sanitized error, failing command, platform, package installation method, ROCm/PyTorch/Python versions, and the intended Python environment. Do not repeatedly import a package that segfaults.

## Procedure

1. Classify the first error as missing module, missing shared library, undefined symbol, binary/ABI mismatch, or UNKNOWN. Quote only the relevant error, not the entire application log.
2. Compare the workload's interpreter with the environment where packages were installed. Query `python --version`, `python -m pip show torch`, and `python -m pip check` where pip manages that environment. For other managers, use their read-only metadata queries.
3. Compare Python ABI, framework build, ROCm release, platform, and GPU support against one matching public framework installation path. An unset HIP version in an importable PyTorch build suggests the wrong backend, not a reason to append random library paths.
4. If the error names a file, inspect only its existence and package ownership using the distribution's read-only package database or environment-manager metadata. Treat paths as potentially private. Do not execute unknown binaries, run `ldd` on untrusted artifacts, or search the whole filesystem.
5. Check whether a mixed package source, multiple ROCm installations, or a stale `LD_LIBRARY_PATH`/`PYTHONPATH` could explain the observed resolution. Request only relevant sanitized path entries, never a full environment dump. Distinguish evidence from a proposed explanation.
6. Propose one minimal repair tied to a documented compatible package set, preferably in an isolated environment. Stop before reinstalling, deleting packages, editing loader configuration, creating symlinks, or changing environment variables.

## Output

Return the error class, observed package/interpreter facts, one ranked hypothesis, the cheapest discriminating check, and a proposed repair requiring separate consent. Mark unresolved ownership/version information UNKNOWN. Do not claim a fix before it is tested.

## Safety

No arbitrary library downloads, cross-version symlinks, global library-path edits, verification bypasses, or automatic package removals. Redact credentials, personal identifiers, private paths, and customer data. Do not upload logs automatically.

## Public References

- [ROCm installation and framework guidance](https://rocm.docs.amd.com/en/latest/install/rocm.html)
- [Compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)
- [Known release issues](https://rocm.docs.amd.com/en/latest/about/release-notes.html)