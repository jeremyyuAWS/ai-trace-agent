---
name: trace-debugger
description: Debug AI application issues using traces — latency analysis, error diagnosis, cost breakdowns, and span inspection
license: MIT
allowed-tools: Read Edit Bash
metadata:
  author: jeremysyu
  version: "1.0.0"
  category: observability
---

# Trace Debugger

## When to Use
When a user has traces in Langfuse or LangSmith and needs help diagnosing issues — slow responses, errors, high costs, quality drops, or missing traces.

## Langfuse Trace Analysis

### Fetch and Inspect Traces
```python
from langfuse import Langfuse

langfuse = Langfuse()

# Get recent traces
traces = langfuse.fetch_traces(
    limit=20,
    order_by="timestamp",
)

for trace in traces.data:
    print(f"{trace.name} | {trace.latency:.1f}s | ${trace.total_cost:.4f} | {trace.output_token_count} tokens")
```

### Find Slow Traces
```python
traces = langfuse.fetch_traces(limit=100)

slow_traces = [t for t in traces.data if t.latency and t.latency > 5.0]
for t in slow_traces:
    print(f"SLOW: {t.id} | {t.name} | {t.latency:.1f}s")
    # Fetch observations (spans/generations) for the trace
    observations = langfuse.fetch_observations(trace_id=t.id)
    for obs in observations.data:
        print(f"  └─ {obs.name}: {obs.end_time - obs.start_time}")
```

### Cost Analysis
```python
traces = langfuse.fetch_traces(limit=500)

total_cost = sum(t.total_cost or 0 for t in traces.data)
by_model = {}
for t in traces.data:
    observations = langfuse.fetch_observations(trace_id=t.id)
    for obs in observations.data:
        if obs.type == "GENERATION":
            model = obs.model or "unknown"
            by_model[model] = by_model.get(model, 0) + (obs.calculated_total_cost or 0)

print(f"Total cost: ${total_cost:.4f}")
for model, cost in sorted(by_model.items(), key=lambda x: -x[1]):
    print(f"  {model}: ${cost:.4f}")
```

### Error Diagnosis
```python
traces = langfuse.fetch_traces(limit=100)

error_traces = [t for t in traces.data if t.level == "ERROR"]
for t in error_traces:
    print(f"ERROR: {t.id} | {t.name}")
    observations = langfuse.fetch_observations(trace_id=t.id)
    for obs in observations.data:
        if obs.level == "ERROR":
            print(f"  └─ {obs.name}: {obs.status_message}")
```

## LangSmith Trace Analysis

### Fetch and Inspect Runs
```python
from langsmith import Client

ls_client = Client()

runs = ls_client.list_runs(
    project_name="my-project",
    execution_order=1,  # top-level runs only
    limit=20,
)

for run in runs:
    latency = (run.end_time - run.start_time).total_seconds() if run.end_time else None
    print(f"{run.name} | {latency:.1f}s | {run.total_tokens} tokens | {run.status}")
```

### Find Errors
```python
error_runs = ls_client.list_runs(
    project_name="my-project",
    is_root=True,
    error=True,
    limit=20,
)

for run in error_runs:
    print(f"ERROR: {run.id} | {run.name}")
    print(f"  Error: {run.error}")
    # Get child runs for the error trace
    children = ls_client.list_runs(
        project_name="my-project",
        trace_id=run.trace_id,
    )
    for child in children:
        if child.error:
            print(f"  └─ {child.name}: {child.error}")
```

### Latency Breakdown
```python
run = ls_client.read_run(run_id)
children = list(ls_client.list_runs(
    project_name="my-project",
    trace_id=run.trace_id,
))

children.sort(key=lambda r: r.start_time)
for child in children:
    latency = (child.end_time - child.start_time).total_seconds() if child.end_time else 0
    indent = "  " * (child.execution_order - 1)
    print(f"{indent}└─ {child.name}: {latency:.2f}s ({child.run_type})")
```

## Common Issues Checklist

| Symptom | Check | Fix |
|---------|-------|-----|
| No traces appearing | Env vars set? `flush()` called? | Verify keys, add `langfuse.flush()` or check `LANGSMITH_TRACING=true` |
| Missing child spans | Decorator on inner functions? | Add `@observe()` / `@traceable` to nested calls |
| High latency | Which span is slow? | Check span tree — usually the LLM call or retrieval |
| High cost | Which model/call? | Check token counts per generation, consider smaller models |
| Duplicate traces | Multiple SDK instances? | Use singleton pattern, check callback registration |
| Traces but no scores | Scoring code after flush? | Score before `flush()`, or use async scoring |

## Quick Diagnostic Script
```python
"""Run this to check your observability setup."""
import os

checks = {
    "LANGFUSE_PUBLIC_KEY": os.getenv("LANGFUSE_PUBLIC_KEY"),
    "LANGFUSE_SECRET_KEY": os.getenv("LANGFUSE_SECRET_KEY"),
    "LANGFUSE_HOST": os.getenv("LANGFUSE_HOST", "https://cloud.langfuse.com"),
    "LANGSMITH_API_KEY": os.getenv("LANGSMITH_API_KEY"),
    "LANGSMITH_TRACING": os.getenv("LANGSMITH_TRACING"),
}

for key, val in checks.items():
    status = "SET" if val else "MISSING"
    print(f"  {status:7s} {key}")

# Test Langfuse connection
try:
    from langfuse import Langfuse
    lf = Langfuse()
    lf.auth_check()
    print("  Langfuse: CONNECTED")
except Exception as e:
    print(f"  Langfuse: FAILED ({e})")

# Test LangSmith connection
try:
    from langsmith import Client
    ls = Client()
    ls.list_runs(project_name="default", limit=1)
    print("  LangSmith: CONNECTED")
except Exception as e:
    print(f"  LangSmith: FAILED ({e})")
```
