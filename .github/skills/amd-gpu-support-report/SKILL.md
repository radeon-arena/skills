---
name: amd-gpu-support-report
description: 'Turn existing AMD GPU troubleshooting evidence into a sanitized community issue or support handoff draft. Use when a user wants a bug report or escalation summary. Does not collect new diagnostics, reproduce failures, submit tickets, or publish anything.'
---

# Draft an AMD GPU Support Report

Community guidance using public sources, not an official AMD support service.

## Task and Inputs

Use only evidence already supplied by the user or collected with authorization. Ask for the intended audience and destination: public community issue, project issue tracker, or private OEM support. Missing evidence is a stated gap, not permission to run diagnostics.

## Procedure

1. Separate observations, user-reported facts, hypotheses, and missing evidence. Preserve the first complete relevant error and symptom timeline; do not invent root cause or hardware-failure claims.
2. Include only the versions and context needed to reproduce: exact GPU/APU, host/guest OS, kernel, driver, runtime, framework, Python, container image where relevant, and the documented support status. Cite the checked public release-specific compatibility source if available.
3. Reduce the supplied reproduction to the smallest faithful sequence. Do not execute it, expand it into stress testing, or include proprietary code/data. If the reproduction depends on a private artifact, state that it is unavailable publicly.
4. Redact credentials, tokens, cookies, authorization headers, serials, unique device identifiers, usernames, hostnames, public IPs, private URLs/paths, customer identities, and unrelated personal data. Use typed placeholders such as `[REDACTED_PATH]`. Inspect snippets manually; a regex scan is not clearance.
5. Remove internal-only procedures, nonpublic product details, and quoted private-source material. If a detail's public status is uncertain, omit it or flag it for owner review outside the public draft.
6. Select a destination appropriate to the failing component. A software project tracker is not a substitute for OEM hardware/RMA support. Return the draft for user review; never post, attach dumps, upload logs, or open a ticket automatically.

## Output

Produce a Markdown draft with these sections:

- Title and concise symptom.
- Expected versus actual behavior.
- Environment and platform context.
- Minimal reproduction using only shareable artifacts.
- First error and relevant sanitized evidence.
- Compatibility source and support status, or NOT VERIFIED.
- Changes attempted and observed results.
- Open questions and requested assistance.

Add a separate redaction/gaps note for the user, outside the draft. Never describe a hypothesis as a confirmed diagnosis.

## Safety

No new command execution, external submission, or claims of official support or publication approval. Public-source reconstruction does not authorize redistribution of internal text or attachments.

## Public References

- [ROCm compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)
- [ROCm release notes](https://rocm.docs.amd.com/en/latest/about/release-notes.html)
- [Public TheRock verified issues](https://github.com/ROCm/TheRock/issues?q=is%3Aissue+state%3Aopen+label%3A%22Verified+Issue%22)