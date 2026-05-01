# SDK Quick Reference

## Langfuse Python SDK
- Package: `langfuse` (pip install langfuse)
- Min version: 2.0.0
- Auth: `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`
- Decorator: `from langfuse.decorators import observe, langfuse_context`
- OpenAI drop-in: `from langfuse.openai import openai`
- LangChain callback: `from langfuse.callback import CallbackHandler`
- Always call `langfuse.flush()` before process exit

## LangSmith Python SDK
- Package: `langsmith` (pip install langsmith)
- Min version: 0.1.0
- Auth: `LANGSMITH_API_KEY`, `LANGSMITH_TRACING=true`
- Decorator: `from langsmith import traceable`
- OpenAI wrapper: `from langsmith.wrappers import wrap_openai`
- LangChain: auto-traced when `LANGSMITH_TRACING=true`
- Evaluation: `from langsmith.evaluation import evaluate`

## Integration Matrix

| Framework | Langfuse | LangSmith |
|-----------|----------|-----------|
| OpenAI SDK | Drop-in import | `wrap_openai()` |
| Anthropic SDK | `@observe(as_type="generation")` | `@traceable(run_type="llm")` |
| LangChain | CallbackHandler | Auto (env var) |
| LlamaIndex | `set_global_handler("langfuse")` | `set_global_handler("langsmith")` |
| Custom code | `@observe()` decorator | `@traceable` decorator |
