# Evaluation and verification

[Back to the index](../README.md)

Evaluation design, regression checks, test evidence, property testing, and research about agent performance.

[Evaluating agents](#evaluating-agents) · [Verifying agent work](#verifying-agent-work) · [Lean and fast test loops](#lean-and-fast-test-loops) · [QA agents](#qa-agents) · [Property testing and model checking](#property-testing-and-model-checking) · [Verified languages to watch](#verified-languages-to-watch) · [Benchmarks and research](#benchmarks-and-research)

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
- [It’s time to fix your agent’s verification loop — Ben Holmes](https://x.com/BHolmesDev/status/2138010573598032078) · *Article* · Argues that reviewers stall because a passing test count earns little trust, then works through a lean suite, fast checks, QA agents, property tests, and model checking, in that order.
- [Red/green TDD — Simon Willison](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/) · *Article* · Why asking for test-first development gets better results from coding agents.
- [Testing for coding agents — Addy Osmani](https://addyo.substack.com/p/testing-for-coding-agents) · *Article* · Why the best way to improve an agent is to let it check its own work.
- [Using a “chaos loop” to harden the Claude Docs launch — Anthropic](https://claude.dev/blog/chaos-loop-claude-docs-launch/) · *Article* · A case study in hardening a collaborative editing service.
- [Verification loop changes — Agentic Engineering Toolkit](https://github.com/tchrlton/agentic-engineering-toolkit/pull/34) · *Project* · A test-gardening skill, a pull request evidence format (Ran, Observed, Not verified), and an exhaustive state test of a job gate that turned up a reset race.

## Lean and fast test loops

Agents copy the tests they find and rerun the checks on every turn, so a smaller, faster suite pays off in every conversation.

- [Biome](https://biomejs.dev/) · *Tool* · A Rust-based linter and formatter for JavaScript and TypeScript in a single tool.
- [ESLint caching — ESLint](https://eslint.org/docs/latest/use/command-line-interface#caching) · *Docs* · The `--cache` flag, which skips unchanged files and is the quickest win for repeat lint runs.
- [Oxlint — Oxc](https://oxc.rs/docs/guide/usage/linter.html) · *Tool* · A Rust-based linter with ESLint-compatible rules that can run beside ESLint for the plugins it does not cover yet.
- [Playwright](https://playwright.dev/) · *Tool* · End-to-end tests that drive a real browser, a better choice than a mock page environment an agent invents.
- [The /tdd skill — Matt Pocock](https://www.aihero.dev/skills-tdd) · *Skill* · Red-green-refactor rules that an agent can also use to find tests tied to implementation details.
- [Vitest](https://vitest.dev/) · *Tool* · A Vite-native test runner that replaces Jest in most web projects and runs faster.

## QA agents

- [Open Factory Spec — Warp](https://github.com/warpdotdev/open-factory-spec) · *Spec* · A declarative format for the steps an agent follows, such as a post-merge QA run that may open a revert pull request.
- [Verifying changes with Computer Use — Warp](https://docs.warp.dev/factories/use-cases/computer-use-verification/) · *Docs* · Has an agent check the rendered interface and post screenshots or recordings to the pull request.

## Property testing and model checking

A property test states a rule that must hold for any input and lets a library search for a counterexample. A model checker explores every ordering of events up to a bound. In the maintainer’s projects the first properties paid off quickly: save-format round trips in a private browser game found two bugs triggered by unusual key names, and the same approach in a public toolkit found three gaps in an image decoder.

- [Differential property test — Agentic Game Development Toolkit](https://github.com/tchrlton/agentic-gamedev-toolkit/pull/18) · *Project* · Checks that the TypeScript and Rust versions of a timing analyzer agree on generated input, and adds a scripted playthrough QA skill.
- [fast-check](https://fast-check.dev/) · *Tool* · Property-based testing for JavaScript and TypeScript that shrinks a failing input to a small counterexample.
- [Formal verification for coding agents — Ben Holmes](https://www.youtube.com/watch?v=V549brOY5ow) · *Talk* · A video tutorial on fast-check, TLA+, and Bend from Warp.
- [Go Fuzzing — Go](https://go.dev/doc/security/fuzz/) · *Docs* · The fuzzing built into Go’s test tooling, for finding inputs that crash code or break its invariants.
- [Learn TLA+ — Hillel Wayne](https://learntla.com/) · *Guide* · A practical introduction to writing specifications and checking them with the TLC model checker.
- [Small scope hypothesis revisited — Igor Konnov](https://protocols-made-fun.com/small-scope.html) · *Article* · A TLA+ example of why most bugs appear within small bounds, and how engineers and verification specialists read “small” differently.
- [The TLA+ home page — Leslie Lamport](https://lamport.azurewebsites.net/tla/tla.html) · *Docs* · The specification language and tools for finding race conditions in concurrent and distributed designs.
- [TLA-ts](https://www.tla-ts.com/) · *Tool* · Checks TypeScript code with TLA+, so the model is less likely to drift from the code it describes.
- [Using lightweight formal methods to validate a key-value storage node in Amazon S3 — Amazon](https://www.amazon.science/publications/using-lightweight-formal-methods-to-validate-a-key-value-storage-node-in-amazon-s3) · *Paper* · How the S3 team checks a production storage node against an executable reference model with property tests and model checking.

## Verified languages to watch

Languages that check code against stated laws or proofs. They are early, so they are worth tracking rather than migrating to.

- [Bend](https://bend-lang.com/) · *Tool* · A language in which you state laws that must hold for every input, and proofs check them.
- [Blood](https://blood-lang.org/) · *Tool* · A memory-safe compiled language with typed effects and built-in verification.
- [Lean](https://lean-lang.org/) · *Tool* · A theorem prover and functional programming language, and the model for the proof checking these languages bring to application code.
- [Rattle — Anthropic](https://github.com/anthropics/rattle) · *Repository* · A research-preview, Rust-like language with dependent types for proving programs correct down to the compiled binary; not maintained.

## Benchmarks and research

- [AGENTS.md outperforms skills in our agent evals — Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) · *Article* · Results from Next.js 16 API evals comparing a docs index with skills.
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) · *Paper* · Measures how repository-level instructions affect agent performance and cost.
- [SWE-bench](https://www.swebench.com/) · *Benchmark* · Evaluate code changes against real repository tasks and compare reported results.
