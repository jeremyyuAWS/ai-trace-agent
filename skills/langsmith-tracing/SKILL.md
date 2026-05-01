---
name: langsmith-tracing
description: Instrument AI applications with LangSmith tracing — runs, feedback, monitoring, and annotation queues
license: MIT
allowed-tools: Read Edit Bash
metadata:
  author: jeremysyu
  version: "1.0.0"
  category: observability
---

# LangSmith Tracing

## When to Use
When a user wants to add LangSmith tracing to their AI application, set up monitoring, or manage annotation queues.

## Environment Setup
```bash
pip install langsmith
# Required env vars
export LANGSMITH_API_KEY="lsv2_..."
export LANGSMITH_TRACING=true
export LANGSMITH_PROJECT="my-project"  # optional, defaults to "default"
```

## Python SDK Tracing

### Decorator-Based (Recommended)
```python
from langsmith import traceable

@traceable
def my_pipeline(query: str) -> str:
    context = retrieve_context(query)
    response = generate_answer(query, context)
    return response

@traceable(run_type="llm")
def generate_answer(query: str, context: str) -> str:
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": query}],
    )
    return response.choices[0].message.content
```

### Wrap OpenAI Client
```python
from langsmith.wrappers import wrap_openai
from openai import OpenAI

client = wrap_openai(OpenAI())
# All calls through this client are now traced
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello"}],
)
```

### LangChain (Auto-Traced)
```python
# With LANGSMITH_TRACING=true, all LangChain runs are traced automatically
# No additional code needed
chain.invoke({"input": query})
```

### Low-Level Client
```python
from langsmith import Client

ls_client = Client()

# Create a run manually
run = ls_client.create_run(
    name="my-pipeline",
    run_type="chain",
    inputs={"query": query},
    project_name="my-project",
)

ls_client.update_run(
    run.id,
    outputs={"result": response},
    end_time=datetime.now(),
)
```

## Feedback / Scoring
```python
from langsmith import Client
from langsmith.run_helpers import get_current_run_tree

ls_client = Client()

@traceable
def my_pipeline(query: str):
    result = generate_answer(query)
    run_tree = get_current_run_tree()
    ls_client.create_feedback(
        run_id=run_tree.id,
        key="correctness",
        score=1.0,
        comment="Accurate response",
    )
    return result
```

## Metadata and Tags
```python
@traceable(tags=["production", "v2"], metadata={"user_tier": "premium"})
def my_pipeline(query: str):
    return generate_answer(query)
```

## Monitoring Rules
Set up in the LangSmith UI:
1. Go to your project → Monitoring
2. Create rules for: latency thresholds, error rate spikes, cost anomalies
3. Configure alerts via webhook, email, or Slack

## Annotation Queues
```python
ls_client = Client()

# Create a queue for human review
queue = ls_client.create_annotation_queue(
    name="review-queue",
    description="Runs needing human review",
)

# Add runs to the queue
ls_client.add_runs_to_annotation_queue(
    queue_id=queue.id,
    run_ids=[run_id_1, run_id_2],
)
```

## Verifying Traces
After running instrumented code:
1. Go to smith.langchain.com → your project
2. Runs appear in real-time with full span trees
3. Click a run to see inputs/outputs, latency, token counts, and child runs
