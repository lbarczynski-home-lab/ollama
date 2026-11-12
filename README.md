# Ollama

> Version: `0.35.1` | Image: `ollama/ollama:0.35.1` | Upstream: https://github.com/ollama/ollama

Local LLM host running GPU-accelerated model inference on the QNAP NAS (`nas.srv.xbhl.intranet`) and serving internal homelab AI consumers over Traefik HTTPS and direct LAN TCP.

## Service Overview

| Property | Value |
| :--- | :--- |
| **Domain** | `https://ollama.intranet.xbhl.online` |
| **Primary Node** | `nas.srv.xbhl.intranet` (QNAP NAS — Docker Compose) |
| **Deploy Path** | `/share/Container/services/ollama` |
| **Ingress Strategy** | Direct (`traefik` external `proxy` network, `ollama-router` on `websecure` -> `:11434`, plus host port `11434:11434`) |
| **Topology Archetype** | Standalone Application (NVIDIA GPU-accelerated inference server) |
| **Authentication** | None (unauthenticated internal API for intranet consumers; no Traefik `forwardAuth` middleware) |
| **Ecosystem** | Tracked by What's Up Docker (WUD) and consumed upstream by [LiteLLM Proxy](https://llm.ai.intranet.xbhl.online); not registered in Gatus, Homepage, or Authelia |

## Architecture & Communication

```mermaid
flowchart LR
    Clients["LiteLLM Proxy & Intranet Clients"] -->|"HTTPS (ollama.intranet.xbhl.online)"| Traefik["Traefik Reverse Proxy (proxy network)"]
    Clients -->|"Direct TCP :11434"| HostPort["nas.srv.xbhl.intranet:11434"]
    Traefik -->|"HTTP :11434"| Ollama["Ollama Container (ollama.ctr.xbhl.intranet)"]
    HostPort --> Ollama
    Ollama <-->|"Docker GPU Reservation (nvidia: all)"| GPU["QNAP NAS NVIDIA GPU Runtime"]
    Ollama <-->|"Read/Write (/root/.ollama)"| DataVol["Local Named Volume (data)"]
```

- **Container & Ingress (`src/docker-compose.yml`)**: Single `ollama` service (`container_name: ollama`, `hostname: ollama.ctr.xbhl.intranet`, `restart: unless-stopped`) attached to the external `proxy` Docker network. Routed via Traefik `websecure` TLS router `ollama-router` (`Host(\`${OLLAMA_DOMAIN:?err}\`)` -> container port `11434`) without `authelia@file` middleware, and published directly on `11434:11434` for LAN clients. `tty: true` is omitted so CI SSH session disconnects do not stop the daemon.
- **QNAP NAS NVIDIA GPU Reservation**: Reserves all host NVIDIA GPUs via Docker Compose `deploy.resources.reservations.devices` (`driver: nvidia`, `count: all`, `capabilities: [gpu]`).
- **Model Persistence**: Stores downloaded model blobs and manifests in QNAP local Docker named volume `data` (`driver: local`, mounted at `/root/.ollama`).
- **Compose Label Interpolation (`src/.env`)**: `src/docker-compose.yml` omits `env_file:` and passes zero runtime `OLLAMA_*` variables into the container; Docker Compose loads project-root `src/.env` (`OLLAMA_DOMAIN`) solely to interpolate the Traefik router host rule.
- **Healthcheck**: Executes `bash -c 'cat < /dev/null > /dev/tcp/localhost/11434 && ollama --version && ollama ps || exit 1'` (`start_period: 5s`, `interval: 5s`, `timeout: 3s`, `retries: 5`) because the minimal upstream `ollama/ollama` runtime image omits `curl` and `wget`.
- **CI Artifact & DinD GPU Test Overrides (`.gitlab-ci.yml`)**:
  - Deploys via the shared `home-lab/automations/docker-compose-service-deployment` CI component (`cloudflare-dns-strategy: "direct"`, `delete-existing-container-files: true`).
  - `setup:generate-build-artifacts` copies `src/.env` to `$BUILD_ARTIFACTS_DIR/.env` and substitutes `OLLAMA_DOMAIN` (`ollama.intranet.xbhl.online`, defined inline in `.gitlab-ci.yml`) via `sed -i`.
  - `test:ollama:docker-compose` overrides the component's Docker-in-Docker compose test with a standalone `echo` skip because GitLab DinD runners lack an NVIDIA GPU runtime (`driver: nvidia`).

## Required GitLab CI/CD Variables

No project-level Category A or Category B CI/CD variables are configured on `home-lab/ollama` (`OLLAMA_DOMAIN` is defined inline in `.gitlab-ci.yml`). Deployment relies exclusively on inherited `home-lab` group variables:

| Variable | Scope | Masked | Purpose |
| :--- | :--- | :--- | :--- |
| `SSH_USER` | `home-lab` group | No | SSH username for deployment on `nas.srv.xbhl.intranet` |
| `SSH_PRIVATE_KEY` | `home-lab` group | Yes | SSH private key for `nas.srv.xbhl.intranet` |
| `CLOUDFLARE_ZONE_ID` | `home-lab` group | Yes | Cloudflare Zone ID for DNS record management |
| `CLOUDFLARE_DNS_API_TOKEN` | `home-lab` group | Yes | Cloudflare API token for `ollama.intranet.xbhl.online` (`direct` strategy) |

## Upgrades & Maintenance

- **Upstream & Wrapper Sources**: Standard (tracked via `wud.link.template`).
- **Version & Flavor Constraints**: Official `ollama/ollama` CUDA/CPU base image pinned to strict `X.Y.Z` SemVer in `src/docker-compose.yml` (`wud.tag.include=^\d+\.\d+\.\d+$$`); excludes `-rocm` and `-rc*` tags.
- **Intentional Choices (Do Not Propose)**: Exposes unauthenticated Traefik HTTPS (`ollama.intranet.xbhl.online`) and direct host port `11434:11434` for internal API consumers (`home-lab/litellm` — do not add `authelia@file`); omits `tty: true` (`c9061414`); uses `bash` `/dev/tcp/localhost/11434` + `ollama` CLI healthcheck because the minimal upstream runtime image omits `curl` and `wget`; persists model weights in local QNAP Docker volume `data:/root/.ollama` (`driver: local`, not NFS — do not rename `data`).
- **Upgrade & CI Gotchas**: `src/docker-compose.yml` omits `env_file:` and relies on project-root `.env` for `${OLLAMA_DOMAIN:?err}` label interpolation — keep `src/.env` at root (do not move to `src/envs/*.env`), populated via the `setup:generate-build-artifacts` override (`cp src/.env` + `sed -i`); `.gitlab-ci.yml` overrides `test:ollama:docker-compose` as a no-op `echo` because CI DinD runners lack an NVIDIA GPU runtime (`driver: nvidia`), and `delete-existing-container-files: true` purges `/share/Container/services/ollama` on deploy while preserving named volume `data`.
