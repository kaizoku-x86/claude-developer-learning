# Streaming Responses

## Learning objectives

- Explain the core concepts and their application boundaries.
- Diagnose the failure scenario and justify a safe implementation.

## Streaming responses and interruption safety

With `stream: true`, the Messages API delivers SSE events over an open HTTP connection. This is not automatic conversation persistence.

- Initialize message state on `message_start` and accumulate blocks by index.
- Collect `input_json_delta` fragments before parsing tool input at `content_block_stop`; preserve thinking signatures when required.
- Read `stop_reason` from `message_delta`; usage counters are cumulative.
- Handle `ping`, stream errors, and unknown event types gracefully.
- Require `message_stop` before committing the assistant turn to history. A completed stream can still contain truncated output or require tool execution.

For client tools, a conservative application policy is to wait for the complete message and validate arguments and authorization before executing side effects. If the stream fails, retry from the last complete turn, accounting for any side effects already performed.

### Review exercise

> A handler appends the assembled assistant message when its stream loop exits, even if `message_stop` never arrived. What is wrong?
>
> The handler confuses transport termination with message completion. Require a completion event, reject incomplete tool inputs, and avoid persisting an interrupted assistant turn as complete.

Official reference: [Streaming Messages](https://platform.claude.com/docs/en/build-with-claude/streaming).

## Practical lab

Prerequisites: a text editor and synthetic inputs. No API credentials are required for this exercise.

Use a synthetic event sequence containing message_start, content_block_start, content_block_delta, content_block_stop, message_delta and message_stop. Remove the last event and compare the two cases.

### Expected result and solution

Only the complete sequence is eligible for committing history under the conservative policy. An interrupted sequence must not trigger a write tool.

## Knowledge check

Which event marks message completion? `message_stop`; `stop_reason` describes the semantic outcome.

## Official reference

- [Technical documentation](https://platform.claude.com/docs/en/build-with-claude/streaming)
