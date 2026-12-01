# Module 2 — Production-Grade Prompting, Agents, and Tool Use

## Production prompting

See the dedicated [Production prompting](units/02-prompt-engineering.md) unit for the explanation, examples and practice.

## Tool-use loop

1. Send `messages` and tool definitions containing `input_schema`.
2. Inspect `stop_reason` and every `tool_use` content block.
3. Validate tool name, arguments, identity, authorization, and execution budget **before running tools**.
4. Append the original assistant response to the conversation history.
5. Return results as `tool_result` blocks referencing their `tool_use_id`, in a `user` role message.
6. Continue with bounded time, iteration, and stop criteria.

## Architecture choices

- **Deterministic pipeline:** predefined tasks, simpler auditing, and strict approvals.
- **Agent:** dynamically chosen steps based on discovered information and iterative work.
- **Multi-agent:** introduce specialization only when its benefit exceeds operational cost and complexity.

## Common mistakes

- Running arbitrary tools proposed by the model.
- Ignoring a second `tool_use` block.
- Breaking the `tool_use.id` ↔ `tool_result.tool_use_id` association.
- Retrying forever or giving a diagnostic agent write access to production resources.

Practice: `pytest -q tests/test_agent.py`.
Reference: <https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview>

## Debugging a prompt — support ticket classifier

See the dedicated [Debugging a prompt — support ticket classifier](units/02-prompting-craft.md) unit for the explanation, examples and practice.

## Strict Tool Use — Kubernetes example

See the dedicated [Strict Tool Use — Kubernetes example](02-structured-outputs.md) unit for the explanation, examples and practice.

## Watch Out — Overlapping Tool Descriptions

**Exam focus:** tool selection, tool-description design, decision boundaries, and the difference between routing failures and argument-schema failures.

### Diagnostic scenario: redundant tool descriptions

A developer has repeatedly observed Claude calling `search_docs` even though the answer is already available in the conversation. The registered tools are described as follows:

> **Developer:** Why does Claude keep calling `search_docs` when the answer is already in the context?
>
> **Senior developer:** What does the description for `search_docs` say?
>
> **Developer:** "Use this to find information about the product."
>
> **Senior developer:** And `get_context_summary`?
>
> **Developer:** "Use this to retrieve relevant information from the current session."
>
> **Senior developer:** Both descriptions imply "find information." Define when **each tool must not be used**, not just when it should be used.

These descriptions lack a clear **decision boundary**. Tool names and parameter schemas may help, but overlapping purposes can still cause incorrect **tool selection**. Repeating the same request is not a reliable fix for a systematic routing problem.

### Clear inclusion and exclusion conditions

| Tool | When to use | When not to use |
|---|---|---|
| `search_docs` | The question requires documentation or information **not already available** in the provided session context. | The answer can be obtained from the existing session context. |
| `get_context_summary` | The relevant information is already available in the current session, and a summary or focused retrieval is useful. | Answering requires external documentation or new information that the session does not contain. |

Example tool descriptions, deliberately short and unambiguous:

> **`search_docs`** — Search documentation when answering requires content not present in the current conversation. Do not call this tool if the answer is already available in session context.
>
> **`get_context_summary`** — Summarize information already present in the current session. Do not use this tool to look up external or new information.

**Watch out:** These rules only work if the application exposes the relevant session context to Claude. If older turns have been truncated, Claude may no longer know that the answer was previously supplied. Tool availability, descriptions, and actual data access must agree; do not claim that a context-summary tool can retrieve data the application has not retained.

**When to merge tools:** If two tools remain difficult to distinguish after their inclusion and exclusion rules are clarified, consider a single tool with an explicit `type` or `mode` parameter. Merge only if their data-access and authorization boundaries permit it.

**Key takeaway:** A good tool description explains **when to call the tool** and **when not to call it**. Fix systematic tool-routing errors at the **tool-definition level**; `strict: true` addresses argument-schema conformance, not ambiguous tool purposes.

### Exam-style scenarios

These are **original practice scenarios**, not questions taken from an official certification exam.

#### Scenario 1 — Root-cause identification (single choice)

> Claude selects `search_docs` although a complete answer appears in the current conversation. The two tools have overlapping descriptions. What is the most targeted first change?
>
> A. Increase `max_tokens`.
>
> B. Add explicit inclusion and exclusion conditions to **both** tool descriptions.
>
> C. Enable `strict: true` on both tools without changing descriptions.
>
> D. Retry the request until Claude selects the expected tool.

<details>
<summary>Show answer and rationale</summary>

**Correct answer: B.** The observed issue is ambiguous tool selection, not a malformed argument. Clear decision boundaries target the failure directly.

</details>

#### Scenario 2 — Choosing a tool (single choice)

> The user asks about a product setting, but that setting is not described anywhere in the conversation. `get_context_summary` covers the existing conversation, while `search_docs` retrieves documentation. Which tool should Claude choose?
>
> A. `get_context_summary`, because all product questions are contextual.
>
> B. `search_docs`, because the required information is absent from the supplied context.
>
> C. Both tools, on every request.
>
> D. Neither tool, because tool use is prohibited for factual questions.

<details>
<summary>Show answer and rationale</summary>

**Correct answer: B.** The tool boundary depends on **where the needed information resides**, not merely on the topic of the question.

</details>

#### Scenario 3 — Choosing an architectural remedy (single choice)

> Two read-only tools continue to have essentially identical purposes, even after adding meaningful exclusions. Their authorization requirements are the same. What is a reasonable next design option?
>
> A. Merge them into one tool with an explicit `mode` parameter.
>
> B. Remove all descriptions and rely on function names.
>
> C. Make every parameter required.
>
> D. Increase the number of near-identical tools.

<details>
<summary>Show answer and rationale</summary>

**Correct answer: A.** If distinctions are artificial and permissions are compatible, combining tools can simplify routing. This is a design option, not a universal requirement.

</details>

#### Scenario 4 — Context availability (single choice)

> The descriptions are clear, but an application has dropped earlier conversation turns before sending its next API request. Claude searches externally for information that appeared only in the discarded turns. What should the developer investigate first?
>
> A. Whether prior context was supplied or reliably summarized in the new request.
>
> B. Whether `strict: true` was disabled.
>
> C. Whether the tool name contains an underscore.
>
> D. Whether the model's output JSON has additional properties.

<details>
<summary>Show answer and rationale</summary>

**Correct answer: A.** Exclusion conditions cannot operate on information the model was not given. Inspect the conversation-history and context-management strategy.

</details>

### Practical evaluation checklist

- Test a question **already answered in context** and verify that no unnecessary documentation search is requested.
- Test a question **absent from context** and verify that external retrieval is selected when appropriate.
- Test ambiguous wording, missing history, and misleadingly similar tool names.
- Measure **tool-selection accuracy** and unnecessary calls before and after editing descriptions.
- Check that backend permissions still prevent unintended operations, regardless of the tool selected.

## Lab ideas

- Given a faulty prompt, choose the smallest appropriate technique and justify the choice.
- Identify which technique a proposed solution uses, then measure results with normal and edge cases.
- Compare an enum-validated text router with JSON outputs that use an enum.
- Test arguments that are schema-valid but unauthorized by the tool executor.

## Structured Outputs and limits

The detailed notes on `JSON outputs`, `Strict Tool Use`, `grammar-constrained sampling`, grammar compilation and caching, `refusal`, `max_tokens`, and prefilling compatibility are maintained in the canonical [Structured Outputs guide](02-structured-outputs.md). Keep the practical examples here without duplicating the theory.

## Checkpoint — support-ticket extraction with output constraints

See the dedicated [Checkpoint — support-ticket extraction with output constraints](units/02-prompting-craft.md) unit for the explanation, examples and practice.

## Context engineering

See the dedicated [Context engineering](units/02-context-engineering.md) unit for the explanation, examples and practice.

## Streaming responses and interruption safety

See [Streaming Responses](units/02-streaming.md).

## Choosing a thinking configuration

See [Extended Thinking](units/02-extended-thinking.md).
