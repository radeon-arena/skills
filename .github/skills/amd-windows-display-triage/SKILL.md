---
name: amd-windows-display-triage
description: 'Collect and classify evidence for AMD Radeon or Ryzen graphics driver timeouts, black screens, display corruption, or Windows device errors. Use for Windows display symptoms, not ROCm setup, model failures, or private-symbol GPU debugging.'
---

# Triage a Windows AMD Display Problem

Community guidance using public sources, not an official AMD support service.

## Task and Inputs

Identify whether a display symptom has enough evidence for a driver/application/OEM handoff. Ask for the GPU/APU model, Windows build, driver version, affected display connection, symptom time, and recent driver/application changes. Do not treat a timeout as proof of faulty hardware.

## Procedure

1. For a repeatedly resetting or unstable system, stop repeated reproductions and preserve work. Do not run stress tests.
2. Collect device status without identifiers:

   ```powershell
   Get-CimInstance Win32_VideoController |
     Select-Object Name, DriverVersion, Status, ConfigManagerErrorCode
   ```

3. Ask the user to inspect Reliability Monitor or Event Viewer around the symptom time. Request only relevant event IDs, timestamps, and redacted excerpts, not a full event-log export or memory dump.
4. Establish whether the problem affects one application, one display/connection, or the desktop generally. Compare with the last known working configuration using existing observations first; any new reproduction needs consent.
5. Compare the installed driver with the exact product/OS support page and applicable public release notes. For laptops and OEM-managed devices, check the OEM's supported driver path. A newer generic package is not automatically the correct fix.
6. Return the evidence and one bounded next action. Installing, rolling back, removing drivers, changing cables on a running system, or restarting is outside this evidence-collection task and requires separate approval.

## Output

Return a symptom timeline, device-status result, relevant event summaries, driver/source comparison, classification with confidence, and missing evidence for escalation. Label any hardware-failure theory UNCONFIRMED unless independently established.

## Safety

No private symbols, internal debugger extensions, register writes, firmware changes, TDR registry edits, driver-cleaner utilities, or security-feature changes. Never request credentials or serials. Remove usernames, hostnames, private paths, and customer data; do not upload logs or dumps automatically.

## Public References

- [AMD Driver and Support](https://www.amd.com/en/support/download/drivers.html)