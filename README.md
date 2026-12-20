# Minha IA Expert

**Use different LLMs as one team, over one memory you control.**

Minha IA Expert is a local-first desktop platform for running AI agents powered by different providers — Claude Code, Codex, Gemini/Antigravity and others — while sharing the same permitted context and memory across all of them.

Today, each coding agent keeps its own isolated context. Switching models means losing decisions, project knowledge and history. Minha IA Expert treats memory as user-owned infrastructure: agents are created per subject, each with its own scope and permissions, and every permitted agent reads from the same ai-memory layer instead of starting from zero.

## The core idea

- **One memory, many LLMs.** Context, decisions and knowledge live outside any single model, in a local ai-memory layer (markdown + SQLite FTS5) exposed to agents over MCP.
- **Permission before sharing.** Personal and work scopes never mix. Each agent has an explicit scope; read access comes first, write access only with user approval, and every memory carries provenance (origin, confidence, validity).
- **The user is the master.** A deterministic authorization policy decides what agents may ask each other, what needs a button click, and what is forbidden. The policy is editable in the UI with effect preview, history and undo.
- **Real terminals, real agents.** Each agent runs in its own real CLI terminal, with its own credentials. No credential is copied between agents.

## What is built

- Agent orchestration with groups, per-agent command, model and scope
- Shared ai-memory: typed memory (fact, procedure, decision), frontmatter validity, episodic capture pending user approval, offline consolidation suggestions, per-agent opening briefing
- Measured retrieval: FTS5 with deterministic reranking, scope/type/validity/confidence filters before ranking, recall@1 85% and recall@5 87% on a synthetic eval, zero cross-scope leaks in isolation tests
- Durable message queue (SQLite) with claim/lease/idempotency, fan-in, typed handoffs and a single "waiting for you" list for approvals
- Multi-agent bridge: an orchestrator can spawn child agents by role across providers, with worktree isolation, Windows AppContainer containment and VS Code review of the child's worktree
- Security hardening: sandboxed Electron renderer, named preload functions, IPC sender/format validation, navigation and permission denial by default, secret scanning of the packaged product with positive controls
- Credential vault using Windows DPAPI, per-agent credentials, redaction in logs
- Cost and consumption measurement per agent and provider, cost per successful task, routing signals and golden-task gates
- Windows installer with guided first use, versioned releases with published SHA-256, in-app update notice that never downloads or installs silently

## Architecture

```text
User (master)
  |
  v
Minha IA Expert (Electron, local)
  |-- Authorization policy (deterministic, editable, audited)
  |-- Durable queue + handoffs (SQLite)
  |-- ai-memory (markdown + FTS5, typed, provenance) -- MCP --> agents
  |-- Credential vault (Windows DPAPI)
  |-- Consumption / cost measurement
  |
  +-- Agent: Claude Code (own terminal, own credentials, own scope)
  +-- Agent: Codex (own terminal, own credentials, own scope)
  +-- Agent: Gemini / Antigravity (own terminal, own credentials, own scope)
  +-- Child agents spawned by role, contained, in their own worktree
```

Design decisions worth noting:

- **No vector database yet.** For a local corpus of technical terms, commands and decisions, markdown + FTS5 with measured retrieval is auditable and fast. An ADR records the numbers that would justify a hybrid local embedding layer later.
- **Code decides, models execute.** Authorization, routing limits and memory scope are deterministic code, not prompt instructions a model can talk its way around.
- **Honest limits.** DPAPI in the same Windows user is defense in depth, not strong isolation between agents; the product says so. Tests that depend on real user data are isolated with fixtures so suites stay green on a real machine.

## Status

In daily use by its maintainer to orchestrate work and personal agents, evolved in staged, tested increments with automated suites for policy, security, synchronization, authorization UI and installer, including clean-machine install and in-place upgrade tests preserving user data byte for byte.

The installable Windows product is being prepared for launch under the MIT license. This repository is the public showcase and architecture record; it does not contain user data, credentials or employer code.

## Maintainer

Felipe de Oliveira — data/software engineer in Curitiba, Brazil, working with Python, Apache Airflow and applied AI in production. Built because different LLMs should work as one team over one memory the user controls, instead of several isolated chats.
