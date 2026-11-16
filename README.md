# AMD GPU Community Support Skills

A series of independent, single-task skills for AMD GPU setup and first-line community support. This is community-authored guidance based on public documentation, not an official AMD support service or hardware certification.

There is deliberately no root `SKILL.md` and no all-purpose support skill. Each directory below is a standalone skill with its own trigger, inputs, procedure, boundaries, output, and public references. Skills do not automatically invoke one another.

## Project Direction and Status

As decided on 2026-11-16, Skills, MCP and A2A are built on **Radeon Arena**, not RadeonCloud. Complete and launch the Arena experience first, then integrate ChinaADP user management. Current Arena authentication remains in place until that later integration; this is not an anonymous-access policy.

The twelve skills are published in this repository. On 2026-11-16, the server-side knowledge corpus was deployed to the existing Arena A2A service, using the **AMD official community support ROCm FAQ**, its introduction material, these skills and the companion MCP documentation. Authenticated knowledge queries were verified through the public A2A endpoint with source citations. The full FAQ is not bundled here, and ChinaADP integration remains a later phase.

The package's community-authored status does not change the official status of the AMD FAQ used by the server-side knowledge base. Preserve each source's hardware, OS, release, question and page references. The skills remain independently usable without the knowledge service.

## Catalog

| Skill | One task | Deliverable |
|---|---|---|
| [amd-support-environment](.github/skills/amd-support-environment/SKILL.md) | Collect minimal environment facts | Sanitized environment inventory |
| [amd-rocm-compatibility](.github/skills/amd-rocm-compatibility/SKILL.md) | Check an exact configuration against public support requirements | Source-backed compatibility verdict |
| [amd-rocm-linux-install](.github/skills/amd-rocm-linux-install/SKILL.md) | Install the native Linux ROCm runtime | Installation and runtime-verification result |
| [amd-rocm-wsl-setup](.github/skills/amd-rocm-wsl-setup/SKILL.md) | Set up ROCm inside a documented WSL2 configuration | Host/guest setup and verification result |
| [amd-windows-display-triage](.github/skills/amd-windows-display-triage/SKILL.md) | Collect evidence for a Windows graphics/display incident | Symptom timeline and driver/OS evidence |
| [amd-pytorch-rocm-install](.github/skills/amd-pytorch-rocm-install/SKILL.md) | Install supported prebuilt PyTorch in an isolated environment | Package/dependency/import result |
| [amd-pytorch-rocm-smoke-test](.github/skills/amd-pytorch-rocm-smoke-test/SKILL.md) | Verify one tiny PyTorch GPU operation | PASS, FAIL, or SKIPPED with evidence |
| [amd-gpu-detection-triage](.github/skills/amd-gpu-detection-triage/SKILL.md) | Locate the first GPU-visibility failure boundary | OS/runtime/framework visibility comparison |
| [amd-rocm-library-triage](.github/skills/amd-rocm-library-triage/SKILL.md) | Diagnose a library/import resolution failure | Evidence-backed hypothesis and proposed repair |
| [amd-rocm-docker-access](.github/skills/amd-rocm-docker-access/SKILL.md) | Diagnose container-only GPU access on native Linux | Host/container access comparison |
| [amd-instinct-readiness](.github/skills/amd-instinct-readiness/SKILL.md) | Check model-specific Instinct software readiness read-only | Requirements-versus-observations checklist |
| [amd-gpu-support-report](.github/skills/amd-gpu-support-report/SKILL.md) | Draft a report from existing evidence | Sanitized issue/support handoff draft |

## Task Boundaries

Select only the skill matching the immediate request. Installation includes its own narrow completion check, not general troubleshooting. Package import verification and GPU execution verification are intentionally separate. Diagnostic skills propose changes but do not perform repairs. Report drafting does not collect more evidence or publish it.

Native Linux, native Windows, WSL2, and containers have different support and device-access requirements. Do not transfer a command across those boundaries without checking the matching public documentation. No skill is provided here for native Windows ROCm installation, source builds, firmware maintenance, advanced kernel debugging, stress testing, Kubernetes, Slurm, or Apptainer.

## Packaging

The source repository is [radeon-arena/skills](https://github.com/radeon-arena/skills). Open a checkout as a workspace in a client supporting `.github/skills/<name>/SKILL.md`, or install selected skill directories into that client's documented skill location. Every `name` matches its directory. No MCP service, executable collector, background process, or mandatory sibling dependency is included. No user-wide installation is performed by this repository.

The companion [radeon-arena/mcp](https://github.com/radeon-arena/mcp) repository contains separately runnable support-evidence, local-diagnostic, and public-workflow MCP tools. These skills do not require or automatically execute those servers.

## Safety and Sources

Each skill carries its own safety boundaries so it remains usable independently. Default to read-only checks; installations and GPU execution require consent. Never automate firmware, BIOS, security-policy, clocks, voltage, or destructive changes. Never request secrets or upload diagnostics automatically. Sanitize personal, customer, and machine identifiers before sharing.

Use the exact GPU, platform, and release's public requirements at execution time. `latest` documentation can change: record the resolved release-specific source and access date in results. Preview, not listed, unsupported, and unknown are distinct states. Missing tools or telemetry are not proof of hardware failure.

Only public-source procedures belong in this package. Internal systems, private debugger extensions, unpublished implementation details, credentials, and customer examples are excluded. This does not claim legal publication clearance, an official endorsement, or a license grant for third-party material.

## Validation Scope

Static checks cover frontmatter, skill-directory naming, catalog links, required task sections, and syntax of embedded Python examples. No hardware run, driver/package installation, GPU workload, container reconfiguration, or end-to-end client discovery test has been performed. Public references are instructions to verify against current release documentation, not a pinned compatibility guarantee.