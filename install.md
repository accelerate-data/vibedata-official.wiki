# Install Studio (Local Docker)

Studio's local Docker mode runs the published frontend + backend images plus PostgreSQL (and, by default, the observability stack) on any Docker-capable host. No repository clone is required.

> These docs track the currently shipped `vibedata` commands. A dedicated diagnostics command is planned but not yet available.

## Prerequisites

- Docker Engine with the Compose plugin.
- The `vibedata` binary for your platform (attached to each GitHub Release on `accelerate-data/vibedata-official`).
- GitHub CLI logged in on your laptop:
  ```bash
  gh auth login --scopes repo,read:org,workflow
  ```
- A writable `DATA_DIR` (defaults to `~/.vibedata/studio`).

## Steps

1. Install the `vibedata` binary for your platform and put it on your `PATH`:
   ```bash
   curl -fsSL https://github.com/accelerate-data/vibedata-official/releases/latest/download/install.sh | sh
   ```
2. Install the release matching your CLI version (CLI and Studio pair 1:1 by version):
   ```bash
   vibedata install compose
   ```
   Useful flags:
   - `--with-observability` — opt in to the LGTM + Alloy stack on top of the lean default.
   - `--full-observability` — opt in to LGTM + Alloy + Langfuse (largest footprint).

`install compose` uses the matching CLI binary's embedded release image set, renders Compose assets into `DATA_DIR`, pulls the selected images, starts PostgreSQL, applies migrations, and starts Studio. During that boot, Studio seeds the bundled-app OAuth clients from the rendered configuration. You do not normally run `vibedata login`, restart the stack, or run `vibedata compose up` after a successful install.

If your laptop is not signed in with GitHub CLI, install reports a **blocked** state with `MISSING_CLI_AUTH`. Run `gh auth login --scopes repo,read:org,workflow`, then run `vibedata install compose` again.

## Confirm it's running

```bash
docker compose ps          # services should be running/healthy
```

## Where state lives

All durable state is under `DATA_DIR`: PostgreSQL data, logs, generated Compose files, credentials, observability data, plugins, OpenHands state, and installer state. Containers are replaceable; this directory is not.

### DuckDB domain storage

DuckDB-backed domains store their database file in a **server-managed location**, not a path you choose. Studio derives it from the domain slug and keeps it under `DATA_DIR`:

```
~/.vibedata/studio/duckdb/<slug>.duckdb   # host
/data/duckdb/<slug>.duckdb                # inside the api container
```

The path is not configurable. The api container can only read files under `DATA_DIR` (mounted at `/data`), so a path anywhere else — for example `/Users/<you>/scratch/db.duckdb` — is unreachable. Creating or updating a DuckDB domain with such a path is rejected at domain-creation time with a remediation message; omit the path and Studio fills it in.
