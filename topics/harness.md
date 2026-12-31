# Harnesses and orchestration

[Back to the index](../README.md)

Long-running sessions, delegation, handoffs, durable state, and feedback loops.

[Harness design](#harness-design) · [Long-running agents and loops](#long-running-agents-and-loops) · [Multi-agent orchestration](#multi-agent-orchestration) · [Tools and plugins](#tools-and-plugins)

## Harness design

- [Agent Harness Engineering — Addy Osmani](https://addyosmani.com/blog/agent-harness-engineering/) · *Article* · Treats every agent mistake as a reason to improve the scaffolding around the model.
- [Agent project setup — Lauren Tan](https://x.com/poteto/status/2137749795133354178) · *Case study* · Diagrams show how one team separates design judgment from automated checks and compares skill edits. The reported revert count measures rollbacks, not all defects.
- [Harness engineering: leveraging Codex in an agent-first world — OpenAI](https://openai.com/index/harness-engineering/) · *Case study* · How one team gave agents repository conventions and feedback they could use.
- [Skill Issue: Harness Engineering for Coding Agents — HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) · *Article* · How to use an agent’s configuration points to improve its output.
- [The Claude Code SDK and the Birth of HaaS — vtrivedy](https://www.vtrivedy.com/posts/claude-code-sdk-haas-harness-as-a-service) · *Article* · On the shift from LLM APIs to harness APIs.
- [Unhobbling agent harnesses — Anthropic](https://claude.dev/blog/unhobbling-agent-harnesses/) · *Article* · When to remove structure that a more capable model no longer needs.
- [Unlocking the Codex harness: how we built the App Server — OpenAI](https://openai.com/index/unlocking-the-codex-harness/) · *Article* · How to embed the Codex agent through a JSON-RPC API.
- [What is a “harness”? — t3.gg](https://t3.gg/blog/post/what-is-a-harness) · *Article* · A plain explanation of what a harness is and how it works.

## Long-running agents and loops

- [Building effective agent automations — Anthropic](https://claude.dev/blog/building-effective-agent-automations/) · *Article* · A walkthrough of a reference implementation with common failure modes.
- [Effective harnesses for long-running agents — Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) · *Guide* · Structure initialization, progress records, and handoffs across sessions.
- [Long-running Agents — Addy Osmani](https://addyosmani.com/blog/long-running-agents/) · *Article* · Why single-session agents hit limits, with five patterns for production.
- [Ralph Wiggum as a “software engineer” — Geoffrey Huntley](https://ghuntley.com/ralph/) · *Article* · The post behind the technique of running a coding agent in a while loop.
- [Scaling long-running autonomous coding — Cursor](https://cursor.com/blog/scaling-agents) · *Article* · Findings from running coding agents autonomously for weeks at a time.
- [Self-Improving Coding Agents — Addy Osmani](https://addyosmani.com/blog/self-improving-agents/) · *Article* · Set up continuous coding loops with memory, validation, and risk controls.
- [The Ralph Playbook — Clayton Farr](https://claytonfarr.github.io/ralph-playbook/) · *Article* · A guide to loops that start each iteration with fresh context and keep state in files.

## Multi-agent orchestration

- [A harness for every task: dynamic workflows in Claude Code — Anthropic](https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/) · *Article* · How Claude Code writes and runs its own multi-agent harness for a task.
- [An open-source spec for Codex orchestration: Symphony — OpenAI](https://openai.com/index/open-source-codex-orchestration-symphony/) · *Article* · Turns an issue tracker into an always-on agent system.
- [Building a software factory for AI SDK — Vercel](https://vercel.com/blog/building-a-software-factory-for-ai-sdk) · *Article* · A system that processes issues and pull requests while people control every merge.
- [Claude Code Swarms — Addy Osmani](https://addyosmani.com/blog/claude-code-agent-teams/) · *Article* · How agent teams work, where they shine, and what to watch out for.
- [Configure Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · *Docs* · How to run specialized agents in parallel and define custom ones.
- [Create custom subagents in Claude Code](https://code.claude.com/docs/en/sub-agents) · *Docs* · Define specialized agents for specific tasks and manage context better.
- [Embracing the parallel coding agent lifestyle — Simon Willison](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/) · *Article* · A practitioner’s view on running multiple coding agents at once.
- [How we built our multi-agent research system — Anthropic](https://www.anthropic.com/research/multi-agent-research-system) · *Article* · Engineering challenges and lessons from building Claude’s Research feature.
- [Safely scaling multi-agent teams with Claude Fable 5.2 — Anthropic](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) · *Article* · A 1,000-agent case study using a shared database and layered safety controls.
- [Spec-Driven Design with subagents — 10xDevelopers](https://10xdevelopers.dev/structured/claude-code-with-subagents/) · *Article* · A structured workflow for Claude Code subagents.
- [The Code Agent Orchestra — Addy Osmani](https://addyosmani.com/blog/code-agent-orchestra/) · *Article* · Patterns for coordinating agents, from a first subagent to teams with quality gates.
- [The future of agentic coding: conductors to orchestrators — Addy Osmani](https://addyosmani.com/blog/future-agentic-coding/) · *Article* · Contrasts guiding one agent with managing a fleet of them.
- [Your AI coding agents need a manager — Addy Osmani](https://addyosmani.com/blog/coding-agents-manager/) · *Article* · How delegation and other tech-lead skills apply to running agents in parallel.
- [Your parallel Agent limit — Addy Osmani](https://addyosmani.com/blog/cognitive-parallel-agents/) · *Article* · The mental cost of supervising several agents and how to find your own ceiling.

## Tools and plugins

- [Beads](https://github.com/gastownhall/beads) · *Tool* · A memory upgrade for coding agents.
- [Compound Engineering plugin — Every](https://github.com/EveryInc/compound-engineering-plugin) · *Tool* · The official plugin for Claude Code, Codex, Cursor, and more.
- [firstmate](https://github.com/kunchenguid/firstmate) · *Tool* · Talk to one agent that works with a crew of others.
- [Orca](https://github.com/stablyai/orca) · *Tool* · Work on tasks in separate Git worktrees, annotate changed lines, and send those notes back to the agent.
- [pstack](https://cursor.com/marketplace/cursor/pstack) · *Tool* · Give Cursor a goal and a way to check the result, then let `/poteto-mode` choose a workflow.
- [pstack for Codex](https://github.com/ScriptedAlchemy/pstack-codex) · *Tool* · A Codex port of pstack with skills, playbooks, and an installer.
- [pstack source](https://github.com/cursor/plugins/tree/main/pstack) · *Tool* · Compare the playbooks for investigating a question, fixing a bug, and getting a pull request ready to merge.
- [Symphony — OpenAI](https://github.com/openai/symphony) · *Tool* · Turns project work into isolated, autonomous implementation runs.
- [T3 Code](https://github.com/pingdotgg/t3code) · *Tool* · Give each agent thread its own Git worktree and follow the same threads on desktop, web, or mobile through one server.
- [The Complete Guide to pstack, Part 1 — Lauren Tan](https://poteto.fyi/en/articles/the-complete-guide-to-pstack-pt-1/) · *Article* · Makes the case that a verification skill is the most important item in an agent toolbox.
- [The pstack guide — Cursor](https://github.com/cursor/plugins/tree/main/pstack/docs/guide) · *Guide* · Follow a task from setup through verification, then learn what evidence to ask for when an agent works overnight.
