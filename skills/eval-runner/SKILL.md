---
name: eval-runner
description: Design and run LLM evaluations — datasets, custom scorers, regression detection, and CI integration for both Langfuse and LangSmith
license: MIT
allowed-tools: Read Edit Bash
metadata:
  author: jeremysyu
  version: "1.0.0"
  category: observability
---

# Eval Runner

## When to Use
When a user wants to create evaluation datasets, define scoring rubrics, run evals, detect regressions, or integrate evals into CI/CD.

## Langfuse Evals

### Create a Dataset
```python
from langfuse import Langfuse

langfuse = Langfuse()

dataset = langfuse.create_dataset(name="qa-golden-set")

langfuse.create_dataset_item(
    dataset_name="qa-golden-set",
    input={"query": "What is RAG?"},
    expected_output="RAG stands for Retrieval-Augmented Generation...",
    metadata={"category": "definitions"},
)
```

### Run Evals Against a Dataset
```python
dataset = langfuse.get_dataset("qa-golden-set")

for item in dataset.items:
    # Run your pipeline
    result = my_pipeline(item.input["query"])

    # Link the trace to the dataset item
    item.link(
        trace_id=langfuse_context.get_current_trace_id(),
        run_name="v2-gpt4o",
        run_metadata={"model": "gpt-4o", "prompt_version": "v2"},
    )

    # Score the result
    langfuse.score(
        trace_id=langfuse_context.get_current_trace_id(),
        name="correctness",
        value=evaluate_correctness(result, item.expected_output),
    )

langfuse.flush()
```

### Custom LLM-as-Judge Scorer
```python
@observe()
def evaluate_correctness(output: str, expected: str) -> float:
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": "Score 0-1 how correct the output is vs expected. Return only the number."},
            {"role": "user", "content": f"Output: {output}\nExpected: {expected}"},
        ],
    )
    return float(response.choices[0].message.content.strip())
```

## LangSmith Evals

### Create a Dataset
```python
from langsmith import Client

ls_client = Client()

dataset = ls_client.create_dataset(
    dataset_name="qa-golden-set",
    description="Golden QA pairs for regression testing",
)

ls_client.create_examples(
    inputs=[{"query": "What is RAG?"}],
    outputs=[{"answer": "RAG stands for Retrieval-Augmented Generation..."}],
    dataset_id=dataset.id,
)
```

### Run Evals
```python
from langsmith.evaluation import evaluate

def correctness_evaluator(run, example):
    prediction = run.outputs["result"]
    reference = example.outputs["answer"]
    score = evaluate_correctness(prediction, reference)
    return {"key": "correctness", "score": score}

results = evaluate(
    my_pipeline,
    data="qa-golden-set",
    evaluators=[correctness_evaluator],
    experiment_prefix="v2-gpt4o",
)

print(results.to_pandas())
```

### Built-In Evaluators
```python
from langsmith.evaluation import LangChainStringEvaluator

evaluators = [
    LangChainStringEvaluator("qa"),          # QA correctness
    LangChainStringEvaluator("criteria", config={"criteria": "relevance"}),
    LangChainStringEvaluator("embedding_distance"),
]

results = evaluate(
    my_pipeline,
    data="qa-golden-set",
    evaluators=evaluators,
)
```

## Common Eval Metrics

| Metric | What It Measures | Good For |
|--------|-----------------|----------|
| Correctness | Factual accuracy vs reference | QA, summarization |
| Relevance | Response addresses the query | RAG, search |
| Faithfulness | Grounded in provided context | RAG (hallucination detection) |
| Toxicity | Harmful or inappropriate content | Safety |
| Latency | End-to-end response time | Performance |
| Cost | Token usage and API spend | Budget tracking |
| Embedding distance | Semantic similarity to reference | Open-ended generation |

## CI Integration
```yaml
# .github/workflows/eval.yml
name: LLM Eval
on: [pull_request]
jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install langsmith langfuse openai
      - run: python run_evals.py
        env:
          LANGSMITH_API_KEY: ${{ secrets.LANGSMITH_API_KEY }}
          LANGFUSE_SECRET_KEY: ${{ secrets.LANGFUSE_SECRET_KEY }}
          LANGFUSE_PUBLIC_KEY: ${{ secrets.LANGFUSE_PUBLIC_KEY }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      - run: python check_regression.py --threshold 0.05
```

## Regression Detection Pattern
```python
def check_regression(current_scores, baseline_scores, threshold=0.05):
    regressions = []
    for metric, current in current_scores.items():
        baseline = baseline_scores.get(metric, 0)
        if baseline - current > threshold:
            regressions.append({
                "metric": metric,
                "baseline": baseline,
                "current": current,
                "delta": current - baseline,
            })
    return regressions
```
