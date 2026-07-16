# dynamo/log-report — fixed Terminal-Bench 2 (Harbor) task

Repaired Harbor task for Project Dynamo: parse `/app/access.log` into `/app/report.json`.

## Quick verify (requires Docker + Harbor)

```bash
uv tool install harbor   # or: pip install harbor  (Python 3.12+)
harbor run -p . -a oracle      # expect reward 1
harbor run -p . --agent nop    # expect reward 0
```

If your layout nests the task under a parent folder named `log-report`:

```bash
harbor run -p log-report -a oracle
harbor run -p log-report --agent nop
```

## Expected report

```json
{"total_requests": 6, "unique_ips": 3, "top_path": "/index.html"}
```

## Evidence

See [`evidence/`](evidence/) for local Harbor-contract verifier runs (oracle reward 1, nop reward 0, bugged solution reward 0). Re-run with real `harbor` once Docker is available and paste those trial outputs into the Dynamo form.
# log-report
