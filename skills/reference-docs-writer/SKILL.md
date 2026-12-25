---
name: reference-docs-writer
description: >-
  Reference documentation for lookup-oriented technical facts: API endpoint references, CLI command references, configuration options, parameters, schemas, data dictionaries, error codes, status codes, syntax rules, system limits, and compatibility tables. Use for separating reference material from tasks and concepts, organizing facts for retrieval, and keeping examples complete and accurate.
  Use when incomplete source facts must be represented as unknowns instead of filled with plausible values.
metadata:
  version: "1.3.15"
  risk_tier: low
---

# Reference Docs Writer

## Overview

Create reference topics that let readers quickly find exact facts. Optimize for retrievability, consistent item patterns, complete syntax, accurate examples, and clear boundaries between facts, tasks, and concepts.

Read [references/reference-patterns.md](references/reference-patterns.md) when drafting or revising API, CLI, configuration, schema, error-code, syntax, limits, or compatibility reference material.

## Workflow

1. Identify the reference family: API, CLI, config, schema, error code, status code, syntax, limit, compatibility, or data dictionary.
2. Extract objective facts from the source material. When code, schemas, or generated metadata are available, verify names and inventory claims against the authoritative source for the documented version; follow the source-verification pattern in [references/reference-patterns.md](references/reference-patterns.md). Move procedures to task topics and extended explanation to concept topics instead of burying them in the reference.
3. Choose a retrieval order: alphabetical, numerical, lifecycle order, endpoint path order, or category grouping. Mirror the documented public surface, such as command groups or schema sections, when it helps readers locate the same item in the product. Use one order consistently.
4. Build a fact map before choosing the entry pattern: for each item and attribute, record the value and the source statement that establishes it. Assign `Not specified` immediately when that statement is missing. A selected invocation or example value does not establish type, requiredness, default, or valid-value range. Preserve fields that are explicitly declared, and use `None` or `No options` only for sourced absence. Then choose consistent headings and fill entries from this map; do not decide missing facts while filling a template.
5. Use static item names for headings. Do not use gerund headings such as `Creating a workspace`; gerunds signal task topics.
6. Normally open a method, endpoint, or command description with a third-person present verb stating what it does, such as `Creates`, `Lists`, or `Returns`. For a documented callback, use the `Called by ... when ...` pattern instead, preserving its sourced caller and trigger; see the API doc-comment pattern in the reference. Never open with an imperative; the imperative belongs in task steps. Use precise technical verbs, not anthropomorphic ones such as `knows` or `sees`.
7. Use consistent names for fields, parameters, commands, statuses, and errors. Define acronyms, aliases, and specialized terms at first use or in a glossary-style entry.
8. Present dense facts in tables or definition lists. Keep prose short and only where it clarifies constraints, defaults, or usage boundaries.
9. Keep list items and table rows parallel so readers can compare facts quickly. Use consistent units within a column and format numbers with a space before unit abbreviations, such as `16 GB`. Use the byte system the documented technology actually uses: decimal `kB`/`MB`/`GB` for powers of 1000, binary `KiB`/`MiB`/`GiB` for powers of 1024. Repeat the unit on every range endpoint and join endpoints with `to`, not a hyphen. Preserve every version boundary and its inclusivity: use `2.2 or later` only for an inclusive lower bound, and retain strict bounds, upper bounds, exclusions, and source-defined version semantics. Follow the version-range guidance in the reference; style must not change the set of supported versions. Write rates with `per` in prose.
10. Make syntax complete: document required and optional elements, defaults, valid values, data types, units, constraints, return values, and error behavior. Put literal values, data types, commands, fields, parameters, headers, and error codes in code font.
11. Add examples that match the documented syntax. Use copyable snippets for API/CLI/config references, preserving executable syntax and literal data while keeping synopsis notation and prompt prefixes out of copied command text; if an example is complex, use numbered annotations below the code instead of inline explanation.
12. For API endpoints, include error response information when status codes or failure modes appear. For error-code references, define any headers, fields, or retry signals you mention, such as `Retry-After`. For rate limits, preserve [what is limited, how throttling is signaled, and when retrying is appropriate](references/reference-patterns.md#rate-limits-and-retry-timing). For asynchronous operations, distinguish acceptance from completion; see [asynchronous operation status](references/reference-patterns.md#asynchronous-operation-status). For batch endpoints, separate [batch and item outcomes](references/reference-patterns.md#batch-request-results). For list endpoints, distinguish the page size, continuation signal, and stop rule; follow [collection pagination](references/reference-patterns.md#collection-pagination). For changes protected by a version check, document the [conditional write contract](references/reference-patterns.md#conditional-writes).
13. Where the API documents deduplication, distinguish retrying the same write after a lost response from submitting a new write; see [idempotent request retries](references/reference-patterns.md#idempotent-request-retries). A timeout alone proves neither failure nor safe replay.
14. Track unknown facts while drafting. If the source omits a default, valid value, field type, status behavior, limit, or compatibility boundary, mark it as `Not specified` or an open question instead of inventing it.
15. Add cross-links or "Related topics" only when they help the reader move to a task or concept without cluttering the lookup surface.

## Verification Handoff

Keep a complete draft separate from its review. Give the original request,
versioned sources, and draft to the user- or project-specified reviewer or grader.
Use `technical-docs-reviewer` when available; no particular provider is required.
Prefer a fresh read-only reviewer when available and authorized. Otherwise run
the self-check explicitly and identify it as self-review if reporting the mode.
Do not claim that an unavailable requested grader ran.

Check each finding against the sources before repairing it. Preserve declared
fields and supported facts even if a reviewer proposes suppressing them. By
default, allow one repair and a final review of the complete revision; a caller's
explicit review budget takes precedence. Keep remaining material gaps visible.
After a style or unslop edit, recheck the final scope, values, uncertainty, and
literals. Deliver the reference and consequential gaps; include internal review
records only when requested.

## Completion Criterion

Complete the task only when the reference surface is lookup-ready: all sourced items use the chosen retrieval order and repeated item pattern, required and optional facts are captured where present, unknown values are explicitly marked, examples match the documented syntax, and task or concept material is split out or linked; every applicable self-check item passes.

## Output Shape

Use this default item pattern unless the repo or product already has a reference template:

````markdown
# [Reference family]

Use this reference to look up [item type].

## [Item name]

Purpose: [One-sentence factual purpose.]

Syntax or example:
```text
[Declared syntax, or a selected invocation explicitly labeled as an example]
```

Parameters:
| Name | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| [name] | [type or Not specified] | [yes/no/Not specified] | [default or Not specified] | [description] |

Returns:
[Return value, response shape, output, or side effect.]

Example:
```text
[copyable example]
```

Usage notes:
- [Constraint, restriction, compatibility, or gotcha.]

Related:
- [Task or concept topic, if useful.]
````

## Self-Check

- [ ] The topic is lookup-oriented and does not read like a procedure or explainer.
- [ ] The entries follow a consistent repeated pattern.
- [ ] Entry headings are static nouns or item names, not gerund task headings.
- [ ] Method, endpoint, and command descriptions use the third-person present opener or the documented callback exception, not an imperative; callback caller and trigger facts remain intact.
- [ ] Items are ordered for quick retrieval.
- [ ] Entries match the documented public surface, and counts or trees have a stated scope, source version, and a reproducible check or an explicit verification gap.
- [ ] Tables or lists carry dense facts instead of long paragraphs.
- [ ] Terms, field names, parameter names, and statuses are consistent across entries.
- [ ] Tables and lists use parallel wording and comparable detail.
- [ ] Units are formatted consistently, and comparable table columns use comparable units.
- [ ] Byte units match the technology's actual system (`GB` vs `GiB`), ranges repeat the unit and join endpoints with `to`, and version ranges preserve the source's complete constraints, including inclusive or exclusive endpoints.
- [ ] Required, optional, default, valid values, types, units, restrictions, and error behavior are documented where relevant.
- [ ] Error fields, status codes, and retry signals are documented where relevant.
- [ ] Paginated lists show what advances the request and what ends the list, including short or empty nonterminal pages when documented.
- [ ] Literal values, data types, commands, fields, parameters, headers, and error codes use code font where needed.
- [ ] Examples preserve executable syntax and literal data, exclude unresolved synopsis notation and copied prompt prefixes, and define placeholders that require replacement; complex examples use numbered annotations.
- [ ] Placeholders follow one convention across the doc set (canonical placeholder rules: task-docs-writer).
- [ ] Unknown defaults, valid values, limits, compatibility rules, and response behavior are marked rather than invented.
- [ ] Acronyms and specialized terms are defined at first use or in a glossary-style entry.
- [ ] Related task or concept links are helpful and not used as a substitute for missing facts.
- [ ] Produced-doc headings use sentence case, except entry headings that are literal item names such as `POST /workspaces` (canonical capitalization rules: docs-style-editor).
- [ ] Line wrapping follows the actual shell or language, preserves literal values and behavior, and leaves long lines intact when safe wrapping cannot be verified.

## Gotchas

- Do not use gerund or task-style headings such as `Creating a workspace` for reference entries; use item names such as `POST /workspaces` or `workspace create`.
- Do not mix step-by-step instructions into a reference entry. Link to a task topic instead.
- Do not explain broad architecture in a reference entry. Link to a concept topic instead.
- Do not sort arbitrarily. If the order is not alphabetical or numerical, state the organizing principle.
- Do not turn partial source data into complete-looking tables without marking gaps.
- Do not open a reference description with an imperative: `Creates a task` describes what the API does; `Create a task` belongs in a task step.
- Do not substitute `GB` for `GiB` or the reverse; a wrong byte unit is a factual error, not a style preference.

## Attribution

Parts of this skill are adapted from the Google developer documentation style guide (https://developers.google.com/style), used under CC BY 4.0 and modified. This skill is not affiliated with or endorsed by Google.
