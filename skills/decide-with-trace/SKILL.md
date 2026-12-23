---
name: decide-with-trace
description: Run deterministic eligibility decisions with schema checks, trace output, and explanation for auditability.
---

# Decide With Trace

## When to use

Use this skill when evaluating case data against a published ruleset. Public rulesets need no API key.

## Steps

1. Choose the ruleset:
   - If the caller gave a `ruleset_id` or slug, use it.
   - Otherwise call `aethis_discover_rulesets`, which lists the public catalogue and needs no key. Match the caller's question to a ruleset by name and description. If none fits or several do, show the candidates and ask.
   - For a first try or a demo, use `aethis/concessionary-travel-pass`, a small example written from an invented Act.
   - Only when the caller wants a ruleset from their own account and an API key is configured, use `aethis_list_projects` and then `aethis_list_rulesets`. Both need a key.
2. Call `aethis_schema` and validate provided field values before decision.
3. Call `aethis_decide` with `include_trace: true` and `include_explanation: true`.
4. Return outcome, `ruleset_id`, trace highlights, and explanation summary.
5. If result is `undetermined`, call `aethis_next_question` and return the minimal next required input.

## Guardrails

- Always include the exact `ruleset_id` used in results.
- Never fabricate missing field values.
- In interactive loops, do not ask for the same already-resolved field twice.

## Failure handling

- `validation_error`: return field-level mismatches against schema.
- `not_found`: check the slug against the public catalogue (`aethis_discover_rulesets`).
- `auth_error`: the ruleset or tool needs an API key. Say so, and offer the public catalogue instead.
