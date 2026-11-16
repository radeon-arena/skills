---
name: amd-rocm-compatibility
description: 'Assess whether an exact AMD GPU, OS, driver, ROCm, Python, and framework combination is documented as supported. Use before ROCm setup or when a user asks whether a Radeon, Ryzen APU, or Instinct configuration is supported. Does not install or repair software.'
---

# Check ROCm Compatibility

Community guidance using public sources, not an official AMD support service.

## Task and Inputs

Assess one proposed or existing configuration. Obtain the exact GPU/APU marketing model, host OS/version, execution context, kernel where applicable, driver, target ROCm release, framework/build, and Python version. Ask only for missing values relevant to the selected platform.

## Procedure

1. Open the public compatibility matrix and select the intended release and platform. Follow its product-specific and framework-specific links. Do not combine a legacy Radeon page with a newer unified release's requirements.
2. Check the exact product, not just its architecture or a similarly named GPU. Check native Linux, native Windows, and WSL2 separately; a container does not replace host-driver requirements.
3. Compare every required component against the same release's matrix and installation requirements. For managed Instinct systems, include the public OEM-supported configuration if supplied; do not infer firmware requirements.
4. Record preview status and known limitations from that release's public notes. A missing monitoring/profiling feature is not automatically a broken device.
5. Report DOCUMENTED SUPPORTED, DOCUMENTED PREVIEW, NOT LISTED, DOCUMENTED UNSUPPORTED, or UNKNOWN. Use UNSUPPORTED only for an explicit source statement; a missing row is NOT LISTED. Inaccessible documentation means UNKNOWN, not permission to guess.

## Output

Return a component-by-component comparison with observed/requested value, documented requirement, result, public source URL, release, and access date. Give one overall verdict and the smallest documented alternative if a mismatch exists. Do not promise operation merely because installation succeeds.

## Boundaries

No package changes, architecture overrides, firmware changes, or community-workaround execution. Do not include private product information, internal support matrices, identifiers, or customer data. Share no diagnostics automatically.

## Public References

- [ROCm compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)
- [ROCm release notes](https://rocm.docs.amd.com/en/latest/about/release-notes.html)
- [ROCm installation](https://rocm.docs.amd.com/en/latest/install/rocm.html)