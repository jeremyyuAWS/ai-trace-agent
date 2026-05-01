# ai-trace-agent

Eval and observability agent for tracing AI applications with Langfuse and Langsmith — monitors traces, runs evals, debugs latency, and surfaces regressions.

## Run

```bash
npx @open-gitagent/gitagent run -r https://github.com/jeremyyuAWS/ai-trace-agent
```

## What It Can Do

- **Langfuse Tracing** — Instrument your AI app with Langfuse: decorators, OpenAI drop-in, LangChain callbacks, scoring, sessions
- **LangSmith Tracing** — Instrument with LangSmith: `@traceable`, OpenAI wrapper, monitoring rules, annotation queues
- **Eval Runner** — Design and run LLM evaluations: datasets, custom scorers, LLM-as-judge, regression detection, CI integration
- **Trace Debugger** — Diagnose issues from traces: latency breakdowns, error diagnosis, cost analysis, missing trace debugging

## Structure

```
ai-trace-agent/
├── agent.yaml
├── SOUL.md
├── RULES.md
├── README.md
├── skills/
│   ├── langfuse-tracing/
│   │   └── SKILL.md
│   ├── langsmith-tracing/
│   │   └── SKILL.md
│   ├── eval-runner/
│   │   └── SKILL.md
│   └── trace-debugger/
│       └── SKILL.md
└── knowledge/
    ├── index.yaml
    └── sdk-reference.md
```

## Built with

[gitagent](https://github.com/open-gitagent/gitagent) — a git-native, framework-agnostic open standard for AI agents.
