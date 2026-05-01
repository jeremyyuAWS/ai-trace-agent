---
name: langfuse-tracing
description: Instrument AI applications with Langfuse tracing — spans, generations, scores, sessions, and cost tracking
license: MIT
allowed-tools: Read Edit Bash
metadata:
  author: jeremysyu
  version: "1.0.0"
  category: observability
---

# Langfuse Tracing

## When to Use
When a user wants to add Langfuse tracing to their AI application, view traces, or debug instrumentation issues.

## Environment Setup
```bash
pip install langfuse
# Required env vars
export LANGFUSE_PUBLIC_KEY="pk-..."
export LANGFUSE_SECRET_KEY="sk-..."
export LANGFUSE_HOST="https://cloud.langfuse.com"  # or self-hosted URL
```

## Python SDK Tracing

### Decorator-Based (Recommended)
```python
from langfuse.decorators import observe, langfuse_context

@observe()
def my_pipeline(query: str):
    context = retrieve_context(query)
    response = generate_answer(query, context)
    return response

@observe(as_type="generation")
def generate_answer(query: str, context: str):
    # Your LLM call here
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": query}],
    )
    return response.choices[0].message.content
```

### Low-Level SDK
```python
from langfuse import Langfuse

langfuse = Langfuse()

trace = langfuse.trace(name="my-pipeline", user_id="user-123")
span = trace.span(name="retrieval", input={"query": query})
span.end(output={"docs": docs})

generation = trace.generation(
    name="llm-call",
    model="gpt-4o",
    input=[{"role": "user", "content": query}],
    output=response,
    usage={"input": 150, "output": 80},
)

langfuse.flush()
```

### LangChain Integration
```python
from langfuse.callback import CallbackHandler

handler = CallbackHandler()
chain.invoke({"input": query}, config={"callbacks": [handler]})
```

### OpenAI Drop-In
```python
from langfuse.openai import openai

# All openai calls are now traced automatically
response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello"}],
)
```

## Scoring Traces
```python
from langfuse.decorators import langfuse_context

@observe()
def my_pipeline(query: str):
    result = generate_answer(query)
    # Score inline
    langfuse_context.score_current_trace(
        name="user-feedback",
        value=1,
        comment="Thumbs up",
    )
    return result
```

## Sessions
```python
@observe()
def chat_turn(message: str, session_id: str):
    langfuse_context.update_current_trace(session_id=session_id)
    return generate_response(message)
```

## Verifying Traces
After running instrumented code:
1. Go to your Langfuse dashboard → Traces
2. Filter by trace name or user ID
3. Click a trace to see the full span tree, token usage, latency, and costs
