# Troubleshoot a Local Docker Deployment

> A dedicated `vibedata doctor` diagnostics command is planned but not yet available. Use the commands below with the installed CLI version.

## Exit codes

`vibedata` commands signal outcome via exit code:

| Code | Meaning                                                                                     |
| ---- | ------------------------------------------------------------------------------------------- |
| `0`  | success                                                                                     |
| `1`  | generic error                                                                               |
| `2`  | misuse (bad inputs/flags)                                                                   |
| `3`  | **blocked** — a precondition or recovery guarantee couldn't be met (message explains which) |
| `4`  | not configured                                                                              |

## First checks

```bash
docker compose ps           # are the services up/healthy?
docker compose logs <svc>   # logs for a specific service (e.g. backend, postgres)
```

Application logs are under `DATA_DIR/logs/`.

## Common blocked states (exit 3) and what to do

| Symptom                          | Likely cause                                | Action                                                                                                                    |
| -------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| PostgreSQL unreachable           | container not started or host-port conflict | `docker compose ps`; resolve port conflicts; `vibedata compose restart`                                                   |
| Migrations failed                | CLI/release version mismatch                | confirm the CLI version matches the installed release; re-run `vibedata update compose` for the matching version          |
| Images cannot be pulled          | network or wrong release tag                | confirm the release tag exists on `vibedata-official`; CLI/Studio pairing is strict 1:1                                   |
| `DATA_DIR` path not writable     | permissions                                 | fix ownership/permissions on `DATA_DIR` and retry                                                                         |
| Observability services unhealthy | LGTM/Langfuse not up                        | `docker compose logs` for the obs services, or reinstall without `--with-observability`/`--full-observability` to isolate |

## Recompose

```bash
vibedata compose restart   # restart the stack
vibedata compose down      # stop
vibedata compose up        # start
```

If durable state or generated values are missing and cannot be recovered safely, the CLI reports a blocked state rather than silently replacing material that protects existing data.
