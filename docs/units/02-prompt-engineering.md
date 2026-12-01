# Prompt Engineering Fundamentals

## Learning objectives

- Explain the core concepts and their application boundaries.
- Diagnose the failure scenario and justify a safe implementation.

## Production prompting

Specify the objective, context, boundaries, response format, and success criteria. Use examples when they clarify the target behavior. Validate structured results in code; prompting is **not** a security boundary.

Use the top-level `system` parameter for reusable instructions. XML delimiters distinguish examples and input; they do not enforce permissions. One example is one-shot; multiple examples are few-shot. Include the required response format and missing-data behavior.

## Practical lab

Prerequisites: a text editor and synthetic inputs. No API credentials are required for this exercise.

Compare a vague classification prompt with one specifying labels and two examples. Use three synthetic tickets, including an ambiguous one. Record expected labels before testing.

### Expected result and solution

A stronger prompt specifies precedence and validates the returned label in code. XML alone does not guarantee valid output.

## Knowledge check

Does a system prompt persist automatically across independent API calls? No; the application supplies it.

## Official reference

- [Technical documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
