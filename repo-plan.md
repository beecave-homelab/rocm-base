# Implement the new beecave-homelab/rocm-base repository

## Scope and constraints

- Work only in this repository. Do not clone, download, install, or modify insanely-fast-whisper-rocm or parakeet_rocm; they are not available in this workspace.
- Do not build, pull, run, or smoke-test Docker images locally. This developer machine has no accessible AMD GPU and insufficient disk space for ROCm images. Implement Dockerfiles and CI workflows only; image builds, scans, publishing, and GPU validation must run in GitHub Actions or on a separately provisioned GPU-capable host.
- This repo produces shared Docker base images only. It must not contain application source, model weights/caches, app-specific Python dependencies, or host AMD drivers.
- Do not install ROCm on the host. AMDGPU kernel drivers and host ROCm remain host responsibilities. Containers receive GPU access through /dev/kfd and /dev/dri.
- Target host currently uses ROCm 7.1.1 / AMDGPU and an RX 6600-class GPU (gfx1032). Consumer Compose files may set HSA_OVERRIDE_GFX_VERSION=10.3.0; do not hard-code that override in the generic base image.

## Goal

Publish versioned, reusable GHCR images that let AMD/ROCm projects share the heavyweight OS/ROCm/PyTorch layers while preserving project-specific dependency pinning.

## Required image hierarchy

1. Runtime base:
   - ghcr.io/beecave-homelab/rocm-base:7.1-ubuntu22.04-runtime
   - ROCm 7.1.1-compatible Ubuntu 22.04 runtime foundation.
   - Include only broadly useful runtime tooling: Python, pip, certificates, curl, git, ffmpeg, libsndfile1, and ROCm/HIP runtime and diagnostic tools where appropriate.
   - Avoid compiler/developer packages unless a dependency demonstrably needs them.
   - Include safe common defaults:
     PYTHONUNBUFFERED=1
     ROCM_PATH=/opt/rocm
     ROCM_HOME=/opt/rocm
   - Do not set HSA_OVERRIDE_GFX_VERSION, HIP_VISIBLE_DEVICES, or consumer-specific MIOpen/PyTorch tuning values.

2. PyTorch compatibility layers:
   - ghcr.io/beecave-homelab/rocm-pytorch:7.1-py310-torch2.8
   - ghcr.io/beecave-homelab/rocm-pytorch:7.1-py311-torch2.9.1
   - Both inherit from the runtime base.
   - Install only the exact ROCm-compatible PyTorch stack for their tuple: torch, torchvision if applicable, torchaudio, Triton / pytorch-triton-rocm as required by the tuple.
   - Use AMD’s official ROCm wheel source and pin exact versions. Do not rely on latest tags.
   - Do not install application libraries such as NeMo, Transformers, Gradio, Unsloth, or Whisper packages.

## Why these variants

- Future Whisper and Parakeet consumers use Python 3.10 / PyTorch 2.8-era ROCm dependencies.
- The future Unsloth consumer uses Python 3.11 / PyTorch 2.9.1-era ROCm dependencies.
- Keeping both variants avoids silently changing a consumer’s tested ML stack merely to deduplicate storage.

## Repository layout

- Dockerfile.runtime
- Dockerfile.pytorch-py310-torch2.8
- Dockerfile.pytorch-py311-torch2.9.1
- scripts/smoke-test.sh
- .github/workflows/publish.yml
- .github/workflows/ci.yml
- README.md
- .dockerignore
- Optional: docker-bake.hcl if it makes multi-image builds clearer.

## Build requirements

- Pin every upstream FROM image by digest, retaining the readable tag in a comment or build argument.
- Use non-interactive apt installs with --no-install-recommends, clear apt lists in the same layer, and avoid package-cache retention.
- Use pip --no-cache-dir.
- Make layers stable: copy only requirements/lock inputs before installation steps.
- Use a non-root runtime user only if it does not interfere with generic GPU device-group handling. Do not bake host-specific numeric GIDs into the image.
- Add OCI labels for source repository, description, licenses if known, and revision/version during CI builds.

## GPU smoke test

Create a test that runs inside each PyTorch image and verifies:

- Python starts.
- import torch succeeds.
- torch.version.hip is present.
- torch.cuda.is_available() is true when GPU devices are supplied.
- A small tensor allocation and operation runs on the GPU.
- rocminfo/equivalent diagnostic is attempted when installed.

The script must distinguish “image correctness” from “GPU devices were not passed to this container,” so CPU-only CI does not falsely report ROCm failure. Do not execute this test locally.

## CI and publishing

- Use GitHub Actions.
- On pull requests: build all image variants in CI and run non-GPU checks.
- On pushes to main and version tags: build and push to GHCR.
- Publish immutable tags, such as:
  - 7.1.1-ubuntu22.04-runtime
  - 7.1-py310-torch2.8
  - 7.1-py311-torch2.9.1
  - semantic release tags where appropriate.
- Do not make consumers depend on mutable latest.
- Generate an SBOM and attach/publish it.
- Produce provenance attestations and run a container vulnerability scan; initially report scan findings without failing the workflow unless a severity policy is agreed.
- Configure package visibility/access deliberately. If packages are private, ensure intended consumer repositories have read access through GitHub Actions.
- Start with linux/amd64. Do not claim ARM support.

## Documentation requirements

README must include:

- What the repo is for and explicitly what it is not for: no drivers, applications, or models.
- The image hierarchy and exact tags.
- The host/container boundary: host owns AMDGPU/ROCm driver support; Compose consumers pass /dev/kfd and /dev/dri.
- A minimal consumer Dockerfile example:
  FROM ghcr.io/beecave-homelab/rocm-pytorch:7.1-py310-torch2.8
- A minimal Compose GPU example using /dev/kfd, /dev/dri, video, and render groups; explain that consumers must provide group IDs appropriate to their host.
- How to run the image smoke test on a real AMD GPU host.
- Upgrade policy: new ROCm/Python/PyTorch tuples are additive; never retag an immutable compatibility tag to a different stack.
- Security/update policy for upstream digest updates and CVE remediation.

## Acceptance criteria

- Dockerfiles and GitHub Actions workflows are implemented, reviewed for correctness, and committed; no Docker build, image pull, container run, or scan is performed on the developer machine.
- GitHub Actions builds the runtime image and both PyTorch variants.
- CPU-only CI validates Python and relevant imports.
- On an AMD GPU host, the GPU smoke test works when /dev/kfd and /dev/dri are passed.
- Images publish to GHCR with versioned immutable tags, provenance/SBOM, and OCI metadata.
- No host driver files, models, project source, or consumer application dependencies appear in the images.
- README enables a consumer repository to adopt a base image without needing this repository’s source code.

Do not migrate any consumer project in this task. End by summarizing the image tags configured, CI checks added, and what must be validated by GitHub Actions or a real GPU-enabled Docker host.
