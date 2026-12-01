# Prompting Craft and Debugging

## Learning objectives

- Explain the core concepts and their application boundaries.
- Diagnose the failure scenario and justify a safe implementation.

## Debugging a prompt — support ticket classifier

Scenario: the router expects `BILLING`, `TECHNICAL`, or `ESCALATION`, but a vague instruction produces inconsistent capitalization or entire sentences. Add output constraints and delimited examples:

```text
System: Classify each ticket into exactly one of BILLING, TECHNICAL, ESCALATION. Return only the label.
<example><sample_input>Charged twice for April.</sample_input><ideal_output>BILLING</ideal_output></example>
<example><sample_input>The API returns 429.</sample_input><ideal_output>TECHNICAL</ideal_output></example>
<example><sample_input>I need a supervisor to resolve this dispute.</sample_input><ideal_output>ESCALATION</ideal_output></example>
User: <ticket>I was charged twice for the same month.</ticket>
```

**Improvement:** demonstrate all three classes and define precedence when a ticket fits multiple categories. Validate the label before the router. For a machine-enforced JSON contract, use JSON outputs with an enum-valued field and adapt the consumer accordingly.

Source: [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices).

## Checkpoint — support-ticket extraction with output constraints

Consider a system prompt that requests extraction but does not specify the required format. Unlike the single-label classifier, this task needs three fields. A minimal corrected instruction is:

```text
Extract exactly three fields from each ticket. Return only a JSON object:
- category: string, one of billing, technical, escalation.
- urgency: string, one of low, medium, high, critical.
- summary: string, one sentence describing the issue.
Do not include additional fields or surrounding text.
```

**Curated improvement:** define urgency criteria, category precedence, and what to do when fields are missing. A production deployment blocked by an API key failure may have category `technical`, but urgency depends on an explicit impact policy. Natural-language instructions do not guarantee valid JSON: use [JSON outputs](../02-structured-outputs.md) for enforced machine-readable formats, then validate business rules. Include ambiguous and missing-data test cases.

Sources: [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs).

## Practical lab

Prerequisites: a text editor and synthetic inputs. No API credentials are required for this exercise.

Create a table of billing, technical, escalation and overlapping tickets. Define escalation precedence, then compare the expected label with each candidate output.

### Expected result and solution

Reject unknown labels and extra prose. For extraction, validate all fields and explicitly handle missing urgency evidence.

## Knowledge check

Why does an enum not establish factual accuracy? It restricts permitted values, not their correctness.

## Official reference

- [Technical documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
