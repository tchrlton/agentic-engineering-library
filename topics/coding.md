# Agentic coding

[Back to the index](../README.md)

Working with coding agents on specifications, implementation, and review.

[Getting started](#getting-started) · [Workflows](#workflows) · [Specifications and planning](#specifications-and-planning) · [Review and quality](#review-and-quality) · [Claude Code and Codex](#claude-code-and-codex) · [Careers and industry](#careers-and-industry)

## Getting started

- [Agentic Engineering — Addy Osmani](https://addyosmani.com/blog/agentic-engineering/) · *Article* · Defines the practice around human oversight and engineering rigor.
- [Agentic Engineering Guide — Addy Osmani](https://addyosmani.com/topics/agentic-engineering/) · *Guide* · A curated path through the author’s writing on agents, harnesses, evals, and software quality.
- [Agentic Engineering Patterns — Simon Willison](https://simonwillison.net/guides/agentic-engineering-patterns/what-is-agentic-engineering/) · *Guide* · A practical introduction to writing and verifying software with coding agents.
- [An LLM Codegen Hero’s Journey — Harper Reed](https://harper.blog/2025/04/17/an-llm-codegen-heros-journey/) · *Article* · The stages from code completion to fully autonomous coding agents.
- [My AI Adoption Journey — Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) · *Article* · A firsthand account of adopting agent-assisted workflows and building verification habits.
- [The AI-Native Software Engineer — Addy Osmani](https://addyo.substack.com/p/the-ai-native-software-engineer) · *Article* · A playbook for bringing AI into daily engineering work.

## Workflows

- [Agentic Autonomy Levels — Addy Osmani](https://addyosmani.com/blog/agentic-autonomy-levels/) · *Article* · Six levels of autonomy, and how risk and reversibility should set the ceiling for a task.
- [Agentic Engineering Toolkit](https://github.com/tchrlton/agentic-engineering-toolkit) · *Project* · Reusable skills, evaluation workflows, and a field guide for agent-assisted software work.
- [Agentic Engineering Toolkit field guide](https://tchrlton.github.io/agentic-engineering-toolkit/) · *Guide* · Setup steps and a worked example for the toolkit, starting from a disposable checkout.
- [AI-Driven Prototyping: v0, Bolt, and Lovable Compared — Addy Osmani](https://addyo.substack.com/p/ai-driven-prototyping-v0-bolt-and) · *Article* · A January 2025 comparison of three prototyping tools.
- [Brownfield Agentic Engineering — Addy Osmani](https://addyosmani.com/blog/brownfield-agentic-engineering/) · *Article* · How to make hidden constraints visible when running agents in an old codebase.
- [How Anthropic runs large-scale code migrations with Claude Code](https://claude.com/blog/ai-code-migration) · *Article* · A six-step migration process with an open-source starter kit.
- [My LLM coding workflow going into 2026 — Addy Osmani](https://addyosmani.com/blog/ai-coding-workflow/) · *Article* · Specs before code, small chunks, plenty of context, and frequent commits.
- [Tried and not adopted — Agentic Engineering Toolkit](https://github.com/tchrlton/agentic-engineering-toolkit/blob/main/research/not-adopted.md) · *Project* · A record of ideas the toolkit considered and left out.
- [VoidZero Performance Playbook](https://perf.voidzero.dev/) · *Guide* · Prompts for measuring and improving JavaScript builds, test runs and agent feedback loops while checking that behavior stays the same.
- [Why I use Cline for AI Engineering — Addy Osmani](https://addyo.substack.com/p/why-i-use-cline-for-ai-engineering) · *Article* · An early 2025 assessment of one coding assistant.

## Specifications and planning

- [Spec Kit — GitHub](https://github.com/github/spec-kit) · *Tool* · Structured processes and reusable templates for spec-driven development.
- [Spec-driven development with AI — GitHub](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) · *Article* · An introduction to the open-source Spec Kit.
- [What Actually Is Claude Code’s Plan Mode? — Armin Ronacher](https://lucumr.pocoo.org/2025/12/17/what-is-plan-mode/) · *Article* · What plan mode does, from someone who plans without it.

## Review and quality

- [Agent pull requests are everywhere. Here’s how to review them. — GitHub](https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/) · *Article* · What to look for in agent-written pull requests and where issues tend to hide.
- [Agentic Code Quality — Addy Osmani](https://addyosmani.com/blog/agentic-code-quality/) · *Article* · Argues that quality now depends on the constraints and checks you set around agents.
- [Agentic Code Review — Addy Osmani](https://addyosmani.com/blog/agentic-code-review/) · *Article* · How review changes when deciding whether to trust code is harder than writing it.
- [The 80% Problem in Agentic Coding — Addy Osmani](https://addyosmani.com/blog/the-80-problem-in-agentic-coding/) · *Article* · On managing comprehension debt when agents write most of the code.
- [Treat AI-generated code as a draft — Addy Osmani](https://addyosmani.com/blog/treat-ai-generated-code-as-a-draft/) · *Article* · Why human reading and ownership still matter for agent-written code.

## Claude Code and Codex

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) · *Docs* · Supply missing context, give the agent a check to run, and enforce the rules that matter.
- [Claude Code hooks reference](https://code.claude.com/docs/en/hooks) · *Docs* · Hook events, configuration schema, JSON formats, and exit codes.
- [Claude Code in the cloud: a field guide to cloud sessions — Anthropic](https://claude.dev/blog/claude-code-in-the-cloud/) · *Article* · Workflows that suit cloud sessions, illustrated with four real ones.
- [Claude Code is My Computer — Peter Steinberger](https://steipete.me/posts/2025/claude-code-is-my-computer) · *Article* · A personal account of giving an agent full system access. Read it alongside the [safety page](safety.md).
- [Codex best practices](https://developers.openai.com/codex/learn/best-practices) · *Docs* · Core habits for prompting, planning, and validation in Codex.
- [Codex CLI](https://developers.openai.com/codex/cli) · *Docs* · How to use Codex from the terminal and in scripts.
- [Codex configuration reference](https://developers.openai.com/codex/config-reference/) · *Docs* · A searchable reference for config.toml and requirements.toml.
- [Customize Code Review in Claude Code](https://code.claude.com/docs/en/code-review-customize) · *Docs* · Tune what gets flagged on pull requests with REVIEW.md and CLAUDE.md.
- [Extend Claude Code: features overview](https://code.claude.com/docs/en/features-overview) · *Docs* · When to use CLAUDE.md, skills, subagents, hooks, MCP, and plugins.
- [Getting started with Claude Code mods — Anthropic](https://claude.dev/blog/getting-started-with-claude-code-mods/) · *Article* · Build a mod from an empty folder, then tour two larger ones.
- [Rethinking Claude Code best practices — Anthropic](https://claude.dev/blog/rethinking-claude-code-best-practices/) · *Article* · Why the advice moved from the prompt to your setup, with a focus on long-running sessions.
- [The unreasonable effectiveness of HTML — Anthropic](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/) · *Article* · Why Claude Code team members ask for HTML output instead of Markdown.

## Careers and industry

- [Agentic Skill Decay — Addy Osmani](https://addyosmani.com/blog/agentic-skill-decay/) · *Article* · Why building expertise has to be deliberate when agents can finish the task for you.
- [AI-Assisted Engineering: My 2025 Substack Recap — Addy Osmani](https://addyosmani.com/blog/ai-assisted-engineering/) · *Article* · A recap of a year of articles on AI and software engineering.
- [Coding for the Future Agentic World — Addy Osmani](https://addyo.substack.com/p/coding-for-the-future-agentic-world) · *Article* · The promise and reality of autonomous coding agents as of mid-2025.
- [How Claude Code is used in practice — Anthropic](https://www.anthropic.com/research/claude-code-expertise) · *Article* · Research on task mix, human-AI collaboration, and success rates in interactive coding.
- [How Good Is AI at Coding React (Really)? — Addy Osmani](https://addyosmani.com/blog/how-good-is-ai-at-coding-react-really/) · *Article* · What benchmarks show about isolated tasks compared with multi-step integrations.
- [The Agent-Era Career — Addy Osmani](https://addyosmani.com/blog/career-advice-age-of-agents/) · *Article* · Argues for building judgment in work that has no answer key.
- [The reality of AI-assisted software engineering productivity — Addy Osmani](https://addyo.substack.com/p/the-reality-of-ai-assisted-software) · *Article* · A look at 2025 data that finds modest, uneven gains.
