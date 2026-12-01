# Context Engineering

## Learning objectives

- Explain the core concepts and their application boundaries.
- Diagnose the failure scenario and justify a safe implementation.

## Context engineering

A context window limits the input and generated output of a request, not the lifetime of a session. Select relevant history, instructions, tool definitions and retrieved evidence; reserve capacity for output. Start model evaluation with a balanced candidate such as Sonnet, then compare quality, latency and cost against smaller or larger models using representative tasks.

| Strategy | Trade-off |
|---|---|
| Pruning or rewind | Remove irrelevant history while retaining necessary facts and valid message structure. |
| Compaction | Summarize history to retain continuity; verify important constraints and decisions survive. |
| Clearing | Start a fresh conversation; external project files and persistent configuration may still be available. |
| Subagent handoff | Isolate a scoped task and return relevant findings; total token consumption is not necessarily lower. |

Prompt caching reuses processing of matching prefixes, not context capacity. Explicit `cache_control` breakpoints and automatic caching are available in supported configurations. Cache reads and writes still count toward the window. Token counting estimates input size before inference; check endpoint support for the exact request features.

Retrieval-augmented generation (RAG) supplies retrieved evidence to a model at inference time. Evaluate chunk boundaries, retrieval relevance and prompt assembly separately. An indexed retrieval pipeline and iterative file search are alternative or complementary designs; measure freshness, access control, retrieval quality and cost.

Subagents can specialize in implementation, testing, security review or benchmarking. In Claude Code they have separate context windows and configurable models, instructions and tools. The parent should coordinate dependencies, validate results and retain critical evidence rather than relying solely on summaries.

Official references:

- [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)

## Practical lab

Prerequisites: a text editor and synthetic inputs. No API credentials are required for this exercise.

Create a synthetic context inventory with a 100-token budget: instructions 20, evidence 35, irrelevant history 30, output reserve 25. Remove irrelevant history and compare totals.

### Expected result and solution

The initial total is 110; pruning yields 80, leaving 20 tokens of headroom. Caching the prefix does not change this arithmetic.

## Knowledge check

Does a cache hit increase context capacity? No; it reuses prefix processing.

## Official reference

- [Technical documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows)
