# Extended Thinking

## Learning objectives

- Explain the core concepts and their application boundaries.
- Diagnose the failure scenario and justify a safe implementation.

## Choosing a thinking configuration

Thinking controls a documented API capability, not whether a model performs any computation at all. On models that accept `thinking: {"type": "disabled"}`, the extended-thinking feature can be turned off. Other models may require adaptive thinking or support different modes. Adaptive thinking can also skip a thinking step; display settings can omit reasoning text. Consult the model-specific configuration table.

Use representative evaluations to decide whether thinking improves a high-volume classifier or a dependent planning task enough to justify its cost. Neither zero accuracy gain for classification nor failure without thinking for planning is guaranteed. Keep the thinking configuration consistent within a tool-use turn.

References:

- [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
- [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking)

Manual thinking and adaptive thinking support depends on the exact model. Preserve required signed and redacted blocks unchanged in tool continuations. Do not infer hidden computation from displayed text.

## Practical lab

Prerequisites: a text editor and synthetic inputs. No API credentials are required for this exercise.

Prepare a model compatibility matrix with columns for model ID, thinking mode, effort and observed result. Use synthetic assistant blocks to check that continuation preserves them unchanged.

### Expected result and solution

A local preservation check can pass without an API call. Leave model-specific acceptance and quality measurements untested until a live evaluation is authorized.

## Knowledge check

Can a signed thinking block be rewritten to reduce tokens? No, preserve required blocks unchanged.

## Official reference

- [Technical documentation](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
