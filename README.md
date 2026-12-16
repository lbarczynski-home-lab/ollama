# Ollama

> Version: `0.40.22` | Image: `ollama/ollama:0.40.22` | Upstream: https://github.com/ollama/ollama

Local LLM inference server providing GPU-accelerated open-weight model execution on the QNAP NAS for internal homelab AI workloads.

## Overview

| Property | Value |
| :--- | :--- |
| **Domain** | `https://ollama.intranet.xbhl.online` |
| **Node** | `nas.srv.xbhl.intranet` (QNAP NAS) |
| **Ingress** | Direct via Traefik (`websecure`) and host TCP `:11434` |
| **Authentication** | None (internal API; client auth enforced upstream by LiteLLM) |
| **Ecosystem** | Tracked by WUD; inference backend for [LiteLLM](https://llm.ai.intranet.xbhl.online) (not in Gatus, Homepage, or Authelia) |

## Architecture & Key Decisions

```mermaid
flowchart LR
    Consumers["LiteLLM Gateway & Intranet Clients"] -->|"HTTPS"| Traefik["Traefik Reverse Proxy"]
    Consumers -->|"Direct TCP :11434"| Ollama["Ollama Inference Server"]
    Traefik -->|"HTTP :11434"| Ollama
    Ollama <-->|"NVIDIA GPU Reservation"| GPU["QNAP NAS GPU"]
```

- **QNAP NAS NVIDIA GPU Acceleration**: Runs on `nas.srv.xbhl.intranet` with Docker Compose NVIDIA GPU device reservations (`driver: nvidia`, `capabilities: [gpu]`) to offload local LLM inference onto dedicated NAS GPU hardware.
- **Gateway-Mediated Internal Ingress**: Routed via Traefik TLS (`websecure` on `proxy`, intentionally without `authelia@file`) and published on host port `11434` so machine-to-machine consumers—primarily the [LiteLLM](https://llm.ai.intranet.xbhl.online) AI gateway, which handles API authentication and unified routing—can query models without interactive SSO redirects.
- **Local Model Serving & Headless Lifecycle**: Stores downloaded model weights on local QNAP storage to avoid network I/O bottlenecks when loading models into VRAM, and omits `tty: true` so non-interactive CI SSH sessions disconnect cleanly without stopping the daemon.
- **Minimal-Image Probing & DinD GPU Bypass**: Checks container health via `bash` `/dev/tcp` and the `ollama` CLI because the minimal upstream image omits `curl` and `wget`, while skipping the CI Docker-in-Docker compose test on GPU-less GitLab runners.

## Upgrades & Maintenance

- **Upstream & Wrapper Sources**: Official [ollama/ollama](https://github.com/ollama/ollama) releases (tracked via `wud.link.template`).
- **Version & Flavor Constraints**: Official `ollama/ollama` CUDA/CPU image pinned to strict `X.Y.Z` SemVer (`wud.tag.include=^\d+\.\d+\.\d+$$`); excludes `-rocm` and `-rc*` tags.
- **Intentional Choices (Do Not Propose)**: Keeps Traefik HTTPS and `:11434` unauthenticated for `home-lab/litellm` (do not add `authelia@file`); omits `tty: true`; uses `bash` `/dev/tcp` + `ollama` CLI healthcheck rather than `curl`/`wget`.
- **Upgrade & CI Gotchas**: Keep project-root `src/.env` for Traefik host label interpolation (`src/docker-compose.yml` omits `env_file:` rather than using `src/envs/*.env`), and retain the no-op `test:ollama:docker-compose` override in `.gitlab-ci.yml` because shared DinD runners lack an NVIDIA GPU runtime.
