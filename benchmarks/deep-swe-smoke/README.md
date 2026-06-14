# DeepSWE smoke suite

Three unmodified tasks selected from
[DataCurve DeepSWE](https://github.com/datacurve-ai/deep-swe) for quick,
repeatable comparisons:

| Task | Language | What it tests |
| --- | --- | --- |
| `anko-default-function-arguments` | Go | Parser and runtime changes for default function arguments |
| `httpx-multipart-response-parsing` | Python | Sync/async streaming, protocol parsing, and validation |
| `yjs-map-conflict-detection` | JavaScript | Deterministic conflict handling and atomic updates |

The tasks retain their official Harbor/Pier structure and executable
verifiers. The `solution/` directories are benchmark artifacts and must not be
made visible to the agent during a run.

## Run

Install Pier:

```bash
uv tool install datacurve-pier
```

Run the full smoke suite:

```bash
pier run \
  -p benchmarks/deep-swe-smoke/tasks \
  --agent mini-swe-agent \
  --model <provider/model>
```

Run one task:

```bash
pier run \
  -p benchmarks/deep-swe-smoke/tasks/anko-default-function-arguments \
  --agent mini-swe-agent \
  --model <provider/model>
```

Use the same agent configuration, token budget, timeout, and model parameters
for every comparison. Record pass/fail, total cost, duration, steps, and token
counts.

## Provenance

- Source: `https://github.com/datacurve-ai/deep-swe`
- Source revision: recorded in `selection.json`
- Selected: 2026-06-14
- License and benchmark-use terms remain those of the upstream repository.
