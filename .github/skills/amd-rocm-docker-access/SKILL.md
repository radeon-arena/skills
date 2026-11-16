---
name: amd-rocm-docker-access
description: 'Diagnose AMD GPU device access in an existing ROCm Docker container on a supported native Linux host. Use when the host sees the GPU but a container does not. Excludes WSL Docker, Kubernetes, Apptainer, host-driver installation, and model troubleshooting.'
---

# Diagnose ROCm Docker GPU Access

Community guidance using public sources, not an official AMD support service.

## Task and Preconditions

Confirm a native Linux host, an authorized Docker workload, working host runtime visibility, GPU model, host driver/runtime, and container image tag/digest. If the host cannot see the GPU, stop at the host boundary. Treat unpinned image tags as incomplete provenance.

## Procedure

1. Compare the host driver and container ROCm/framework version against the public container instructions for that release. A container does not supply or replace the host kernel driver.
2. Inspect only device mappings and numeric group additions, not the full container configuration:

   ```bash
   docker inspect --format '{{json .HostConfig.Devices}}' CONTAINER
   docker inspect --format '{{json .HostConfig.GroupAdd}}' CONTAINER
   ```

   Replace `CONTAINER` with the exact authorized container identifier. Redact names and host paths before sharing. Do not request Docker daemon socket access if the user lacks authorization; it is highly privileged.
3. Compare host device nodes and their numeric group ownership with the container's existing mappings and process groups. For supported native Linux ROCm, check the documented `/dev/kfd` and required `/dev/dri` access. Do not apply these assumptions to WSL2.
4. With consent to execute a read-only command inside the running container, compare visible device nodes and run the installed release-documented runtime enumeration, such as `rocminfo`. A missing binary is NOT TESTED. Do not install tools into the running application container.
5. Identify whether the first difference is image compatibility, missing device mapping, group access, intentional device isolation, or unresolved host integration. Check site security policy before proposing any change.
6. Present only the minimum documented launch-configuration change. Stop before recreating/restarting containers, pulling images, broadening device access, or running a workload. Do not default to `--privileged`, host networking, all-device exposure, or disabled security confinement.

## Output

Return a host-versus-container comparison, the first observed mismatch, sanitized mapping/group evidence, image provenance, and a proposed minimal change requiring approval. Success means runtime visibility only, not framework execution or model readiness.

## Safety

No container environment dumps, credential-bearing inspection output, daemon configuration changes, Docker socket mounts, permission widening, or automatic uploads. Redact usernames, hostnames, private paths, customer identifiers, and secrets.

## Public References

- [ROCm Docker containers](https://rocm.docs.amd.com/en/latest/install/docker-containers.html)
- [ROCm compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)