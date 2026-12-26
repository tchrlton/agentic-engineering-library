# Evaluation and verification

[Back to the index](../README.md)

Evaluation design, regression checks, test evidence, and research about agent performance.

[Evaluating agents](#evaluating-agents) · [Verifying agent work](#verifying-agent-work) · [Benchmarks and research](#benchmarks-and-research)

## Evaluating agents

- [AI Evals: Everything You Need to Know — Hamel Husain](https://hamel.dev/blog/posts/evals-faq/) · *Article* · A guide for engineers and product managers to testing AI systems and analyzing failures.
- [An Engineer’s Guide to AI Code Model Evals — Addy Osmani](https://addyosmani.com/blog/ai-evals/) · *Article* · An explanation of evals, goldens, and hill climbing for coding models.
- [Automating eval design and hillclimbing with Claude — Anthropic](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) · *Article* · Principles for designing evals and improving against them without fooling yourself.
- [Demystifying evals for AI agents — Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) · *Guide* · Design evaluations around observable outcomes and useful traces.
- [Evaluating skill output quality — Agent Skills](https://agentskills.io/skill-creation/evaluating-skills) · *Docs* · Test whether a skill produces good output through eval-driven iteration.
- [How should I evaluate a coding agent? — Hamel Husain](https://hamel.dev/blog/posts/evals-faq/how-should-i-evaluate-a-coding-agent.html) · *Article* · When to use public benchmarks and when to build targeted evals.
- [The LLM evaluation playbook — Confident AI](https://www.confident-ai.com/blog/the-ultimate-llm-evaluation-playbook) · *Article* · How to build outcome-based evals that relate to business metrics.

## Verifying agent work

- [Agentic Verification — Addy Osmani](https://addyo.substack.com/p/agentic-verification) · *Article* · On the bottleneck moving from writing code to knowing it is correct.
- [How the Claude Code team thinks about verification — Anthropic](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) · *Article* · Uses end-to-end, property, and differential tests as evidence for agent work.
- [Red/green TDD — Simon Willison](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/) · *Article* · Why asking for test-first development gets better results from coding agents.
- [Testing for coding agents — Addy Osmani](https://addyo.substack.com/p/testing-for-coding-agents) · *Article* · Why the best way to improve an agent is to let it check its own work.
- [Using a “chaos loop” to harden the Claude Docs launch — Anthropic](https://claude.dev/blog/chaos-loop-claude-docs-launch/) · *Article* · A case study in hardening a collaborative editing service.

## Benchmarks and research

- [AGENTS.md outperforms skills in our agent evals — Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) · *Article* · Results from Next.js 16 API evals comparing a docs index with skills.
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) · *Paper* · Measures how repository-level instructions affect agent performance and cost.
- [SWE-bench](https://www.swebench.com/) · *Benchmark* · Evaluate code changes against real repository tasks and compare reported results.
