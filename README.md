# Jaeger

## Overview

This repository runs a self-hosted Jaeger v2 single-node instance for collecting and viewing distributed traces. It is intended as a shared OTLP/HTTP receiver for multiple services.

## Prerequisites

- Docker and Docker Compose
- Optional: Tailscale, for remote access from devices on the tailnet

## Setup

1. Clone the repository.
2. Create your local configuration:
   ```sh
   cp .env.example .env
   ```
   The defaults work out of the box for a standard local deployment; no edits are required.
3. Start Jaeger:
   ```sh
   docker compose up -d
   ```
4. Verify it is running:
   ```sh
   docker compose ps
   ```
   Then open the UI at `http://localhost:16686` or run `curl http://localhost:16686`.

## Accessing the UI

- Local: `http://localhost:${JAEGER_UI_PORT}` (default: `http://localhost:16686`)
- Via Tailscale: `http://<tailscale-ip>:${JAEGER_UI_PORT}` or `http://<tailscale-hostname>:${JAEGER_UI_PORT}` when MagicDNS is enabled. Find the Pi's Tailscale IP with `tailscale ip -4`.

## Sending Traces (Connecting a Service)

Point any OTLP/HTTP exporter at:

```
http://<host>:4318
```

OTLP clients append `/v1/traces` or `/v1/metrics` automatically. A service typically needs:

```sh
OTEL_EXPORTER_OTLP_ENDPOINT=http://<host>:4318
OTEL_SERVICE_NAME=my-service
OTEL_TRACES_EXPORTER=otlp
```

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `JAEGER_IMAGE_TAG` | `2.20.0` | Pinned Jaeger v2 image tag; change it to upgrade. |
| `JAEGER_SERVICE_NAME` | `jaeger` | Label identifying this Jaeger instance. |
| `JAEGER_OTLP_HTTP_PORT` | `4318` | Host TCP port for the OTLP/HTTP receiver; use an available port from 1-65535. |
| `JAEGER_UI_PORT` | `16686` | Host TCP port for the Jaeger UI; use an available port from 1-65535. |
| `JAEGER_LOG_LEVEL` | `info` | Jaeger log verbosity: `debug`, `info`, `warn`, or `error`. |

## Storage

Jaeger uses embedded Badger storage, so no external database is required. Data is stored in the named `jaeger-badger` Docker volume and persists across restarts. A short-lived `jaeger-init` container assigns that volume to Jaeger's unprivileged v2 runtime user before Jaeger starts. Spans are retained for seven days before Badger automatically expires them. The committed `jaeger.yaml` contains only non-secret service configuration; keep deployment-specific or secret values in the untracked `.env` file. To inspect or back up the data, find the volume at Docker's standard volumes path on the host.

## Upgrading

1. Update `JAEGER_IMAGE_TAG` in `.env` to a newer pinned v2 release.
2. Run `docker compose pull`.
3. Run `docker compose up -d`.

## Stopping / Removing

- Stop while keeping data: `docker compose down`
- Stop and delete all trace data: `docker compose down -v` (destroys the Badger volume)
