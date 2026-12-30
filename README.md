# LLM Tracing Study

A Python decorator that creates an OpenTelemetry span for each LLM call, with latency, input tokens and an estimated cost.

> **Status:** study project. It does not come from client work, and it has no production results.

**[LLM observability](https://jhondados.github.io/portfolio/demos/llm-observability-platform/)**

The demo runs in the browser. It is a separate implementation in the portfolio repository, with its own method and limits.

## What is in the repository

- `observability/tracer.py`: the trace setup and the `trace_llm_call` decorator.

## Known limits

- Tokens are estimated with a GPT-4 tokenizer, so the count for other models is approximate.
- The cost uses one fixed price and ignores output tokens.
- There are no dashboards, alerts, quality scores or prompt-injection detection.
- There are no automated tests.

## License

[MIT](LICENSE)

---

Jhon Martinez · [LinkedIn](https://www.linkedin.com/in/jhon-e-martinez/) · [Portfolio](https://jhondados.github.io/portfolio/)
