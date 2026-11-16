---
name: amd-instinct-readiness
description: 'Perform a read-only software-readiness inventory of an AMD Instinct server against model-specific public requirements. Use for a preliminary handoff check, not formal hardware acceptance, performance qualification, firmware maintenance, or fault injection.'
---

# Check Instinct Software Readiness

AMD Developer Community guidance based on public sources; not an acceptance certification.

## Task and Inputs

Obtain the exact Instinct model, expected GPU count from the system owner, OS/kernel, runtime version, and relevant public OEM/AMD requirements. Ask whether the system is production/shared and which read-only commands are authorized. Do not infer topology or required counts from a different model.

## Procedure

1. Find public requirements for this exact model and software release. Record source URLs and release. If a requirement is only in private documentation or cannot be verified publicly, mark it VERIFY rather than filling it from memory.
2. Record OS/kernel and relevant GPU PCI entries. Compare observed count with the owner's expected count. Missing expected-count evidence is VERIFY, not a failed acceptance check.
3. If already installed and authorized, use `amd-smi --help` to select this release's read-only discovery/version commands. Query only model, count, driver/runtime versions, and documented health fields that are available. Exclude serials and unique identifiers from output.
4. Compare installed `rocminfo` GPU agents with the intended devices. Distinguish CPU agents from GPUs. If tools are missing or a query requires privileges, do not install packages or elevate automatically.
5. Record a health warning only as an observed warning. Use model-specific public thresholds if available; otherwise leave interpretation VERIFY. No stress, bandwidth, multi-GPU collective, reset, or error-injection tests belong in this check.
6. Stop after the evidence table. Any suspected hardware/firmware issue goes to the owner/OEM support process without attempts to repair the system.

## Output

Provide a checklist of requirement, expected value/source, observation, and MATCH, MISMATCH, VERIFY, SKIPPED, or NEEDS-ROOT. Summarize readiness blockers and untested areas. This is not a hardware acceptance certificate, a complete health assessment, or a performance result.

## Safety

No BMC access or credentials, private firmware tools, BIOS/firmware changes, root escalation, service interruption, or hidden register access. Redact usernames, hostnames, serials, private paths, public IPs, and customer data. Do not upload diagnostics automatically.

## Public References

- [ROCm documentation and product guidance](https://rocm.docs.amd.com/en/latest/)
- [Compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)
- [Release notes](https://rocm.docs.amd.com/en/latest/about/release-notes.html)