# Models, cost, and deployment

[Back to the index](../README.md)

Model selection, serving, caching, and telemetry.

[Choosing a model](#choosing-a-model) · [Cost and latency](#cost-and-latency) · [Serving and telemetry](#serving-and-telemetry)

## Choosing a model

- [Building with Claude Sonnet 5.5 — Anthropic](https://claude.dev/blog/building-with-claude-sonnet-5-5/) · *Article* · When to choose Sonnet over Opus, what it costs, and how to tune it.
- [Choosing the right Claude model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) · *Docs* · Questions to ask, two ways to pick a starting model, and how to test the choice.
- [Claude Code model configuration](https://code.claude.com/docs/en/model-config) · *Docs* · Set the model, effort level, extended context, and auto-compact window.
- [GPT-6.3 Astra model page — OpenAI](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · *Docs* · Reference page for a reasoning model aimed at complex coding, visual design, and research.
- [Model selection — OpenAI](https://developers.openai.com/api/docs/guides/model-selection) · *Docs* · A guide to finding the right OpenAI model for a use case.
- [Which Claude model should you build with? — Anthropic](https://claude.dev/blog/which-claude-model-should-you-build-with/) · *Article* · Compares Fable, Opus, Sonnet, and Haiku on cost and how to combine them.

## Cost and latency

- [Batch API — OpenAI](https://developers.openai.com/api/docs/guides/batch/) · *Docs* · Run jobs asynchronously with higher rate limits and better cost efficiency.
- [Claude effort parameter](https://platform.claude.com/docs/en/build-with-claude/effort) · *Docs* · Trade response thoroughness against token use.
- [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) · *Docs* · What a model switch or /compact costs, and how to check your cache hit rate.
- [How we made claude.ai 3x faster in two weeks — Anthropic](https://claude.dev/blog/how-we-made-claude-ai-faster/) · *Article* · A performance sprint, with its benchmarks and guardrails.
- [Prompt caching — Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · *Docs* · Reference for automatic caching, explicit breakpoints, and cache lifetimes.
- [Prompt caching — OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching/) · *Docs* · How prefix reuse works, with tools for diagnosing cache misses.
- [Prompt caching is everything — Anthropic](https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/) · *Article* · How to structure prompts, tools, and compaction around the cache.

## Serving and telemetry

- [llama.cpp](https://github.com/ggml-org/llama.cpp) · *Tool* · Local inference across a range of hardware and quantized models.
- [Ollama](https://ollama.com/) · *Tool* · Run supported models locally.
- [OpenTelemetry semantic conventions for GenAI](https://github.com/open-telemetry/semantic-conventions-genai) · *Spec* · Common conventions for instrumenting model requests and agent runs.
- [vLLM](https://docs.vllm.ai/en/latest/) · *Tool* · Documentation for high-throughput model serving.
