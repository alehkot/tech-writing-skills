# Reference Documentation Patterns

## Contents

- [Use When](#use-when)
- [Source Principles](#source-principles)
- [Topic Boundary Test](#topic-boundary-test)
- [Source Verification](#source-verification)
- [Retrieval Orders](#retrieval-orders)
- [Consistency Rules](#consistency-rules)
- [Version Ranges](#version-ranges)
- [Version-Range Review Cases](#version-range-review-cases)
- [API Endpoint Pattern](#api-endpoint-pattern)
- [Asynchronous Operation Status](#asynchronous-operation-status)
- [Batch Request Results](#batch-request-results)
- [Conditional Writes](#conditional-writes)
- [Idempotent Request Retries](#idempotent-request-retries)
- [Rate Limits and Retry Timing](#rate-limits-and-retry-timing)
  - [When the wait can outlast deduplication](#when-the-wait-can-outlast-deduplication)
- [Collection Pagination](#collection-pagination)
- [Field Presence and Null Values](#field-presence-and-null-values)
- [API Doc-Comment Pattern](#api-doc-comment-pattern)
- [Callback Description Review Cases](#callback-description-review-cases)
- [CLI Command Pattern](#cli-command-pattern)
- [Error Code Pattern](#error-code-pattern)
- [HTTP Problem Details](#http-problem-details)
- [Numbered Annotation Pattern](#numbered-annotation-pattern)
- [Code Sample Rules](#code-sample-rules)
- [Copyable Example Review Cases](#copyable-example-review-cases)
  - [Line-Wrapping Review Cases](#line-wrapping-review-cases)
- [Review Checklist](#review-checklist)
- [Attribution](#attribution)


## Use When

Load this reference for API endpoints, CLI commands, config options, schemas, data dictionaries, error codes, status codes, syntax rules, compatibility matrices, system limits, and other lookup-oriented facts.

## Source Principles

- Reference topics give quick access to facts that support tasks.
- Reference topics should be separate from task and concept topics so readers can retrieve facts without reading procedure or background material.
- Reference material benefits from repeated patterns, tables, lists, and stable ordering.
- Syntax and examples must be complete enough that readers can apply them without guessing.
- Reference headings should be static nouns, item names, or noun phrases, not gerunds that imply a task.
- Consistent terminology and parallel rows help readers compare facts without reinterpreting each entry.
- Incomplete source facts should remain visibly incomplete; a polished table must not imply that unknown defaults, values, limits, or response behavior were supplied.

## Topic Boundary Test

- Task topic: "How do I do this?"
- Concept topic: "What is this and why does it matter?"
- Reference topic: "What exactly are the allowed values, syntax, fields, messages, or limits?"

If the draft answers more than one question, split it or add links between topics.

## Source Verification

- Identify the authoritative source for the documented version: a schema, public command registry, code declarations, captured help output, or supplied specification. Resolve conflicts against that source; if authority or version is unclear, flag the conflict instead of silently choosing.
- Keep actual identifiers and paths. Organize entries around public command groups, endpoint families, or schema sections when that makes lookup easier; do not expose internal implementation details merely to mirror the code tree.
- Prefer an existing generator or read-only inspection command for inventories when available. Check its version, scope, and output before relying on it, and review generated facts for missing descriptions or constraints. Do not run commands that modify the product merely to write its reference.
- Distinguish declarations from examples. A schema or formal syntax declaration can establish types, requiredness, defaults, and valid values; a selected invocation only shows one use. Do not infer those schema facts from argument names, sample values, or the presence of an argument in an example. Label selected invocations as examples instead of promoting them to complete syntax declarations.
- Treat an inventory as evidence only for the facts it contains. A command name or brief description does not establish accepted states, return fields, or the absence of additional options; leave those details unspecified unless the source establishes them.
- For counts and directory trees, state what is included and excluded and tie the claim to the inspected version or snapshot. Include the regeneration command or source location in a short maintenance note. If a fresh check is unavailable, label the snapshot or verification gap; never imply that supplied output was executed during the writing task.

## Retrieval Orders

Choose one:

- Alphabetical by command, property, class, or field name.
- Numerical by status code, message ID, or error code.
- Path order for REST endpoints.
- Category order for related settings or capabilities.
- Lifecycle order only when the facts are naturally consumed in sequence.

## Consistency Rules

- Normally open a method, endpoint, or command description with a third-person present verb stating what it does: `Creates a workspace`, never the imperative `Create a workspace`. The callback form `Called by ... when ...` is an explicit exception; preserve the sourced caller and trigger rather than forcing an active opener. Reserve the imperative for task steps.
- Use precise technical verbs in descriptions, never anthropomorphic ones: a service `returns`, `validates`, or `detects`; it does not `know`, `see`, or `decide to tell` another component anything.
- Use the same term for each field, option, status, and object across all entries.
- Define acronyms, aliases, and specialized terms at first use or in a glossary entry.
- Keep table cells parallel: same grammar, same level of detail, and comparable units.
- Keep lists parallel: do not mix syntax, examples, causes, and recovery actions at the same level.
- Use the same unit within a table column when values are comparable.
- Put a space between a number and a unit abbreviation, and do not pluralize the abbreviation: `16 GB`, not `16GB` or `16 GBs`.
- Use the byte system the documented technology actually uses: decimal `kB`/`MB`/`GB` for powers of 1000, binary `KiB`/`MiB`/`GiB` for powers of 1024. Never substitute one for the other; a wrong byte unit is a factual error, not a style choice.
- Repeat the unit on every number in a range and join the endpoints with `to`, never a hyphen: `5 GiB to 20 GiB`, not `5-20 GiB`.
- Preserve the complete set of versions established by the source; apply the [version-range guidance](#version-ranges), not a blanket `or later` rewrite.
- Write rates with `per` in prose, such as `requests per day`; reserve the slash form for space-constrained tables.
- Never pluralize a class or type name in code font; add a plural noun instead: `Workspace objects`, never `Workspaces` or an invented inflection. The exception is a class name that is also a common term: when the doc uses it generically, in lowercase and plain font, pluralize it as an ordinary word, such as workspaces for the general concept.
- Never attach `'s` to a code element such as a method, class, field, or command. Move the possessive to a following noun (`the parseConfig function's return value`) or rewrite (`the value that parseConfig returns`).
- Match class and type name spelling exactly to the code, including capitalization and spacing.
- Follow one placeholder convention across the doc set, the house `<angle-bracket>` form by default (canonical placeholder rules: task-docs-writer).
- Wrap literal values, data types, commands, fields, parameters, headers, retry signals, and error codes in code font when they appear in prose or tables.
- If you mention a response header or field in a status-code, error-code, or recovery entry, define what it means.
- Use `Not specified` or an explicit open question when the source does not provide a type, default, valid value, limit, compatibility boundary, response field, or error behavior. An empty template field is not evidence of absence: use `None` or `No options` only when the source explicitly says so.
- Avoid `e.g.`, `i.e.`, `etc.`, and `and so on`; use `for example`, `that is`, or a clearly scoped non-exhaustive list (canonical Latin-abbreviation rule: docs-style-editor).

## Version Ranges

Compatibility requirements and affected-version ranges are facts, not just wording choices.

- Use `2.2 or later` for a source-established inclusive lower bound and `2.2 or earlier` for an inclusive upper bound. For a strict bound, use `later than 2.2` or `earlier than 2.2`; do not add the boundary version to the range.
- Keep both endpoints of a bounded range, and state whether each is included. Preserve exclusions and alternatives as well. Do not turn `2.2 or later, but earlier than 3.0` into `2.2 or later`.
- Keep machine-readable constraints, version strings, and configuration literals unchanged. If prose would be ambiguous or cumbersome, reproduce the sourced constraint and explain it without replacing it.
- Use the documented product or ecosystem's ordering and range semantics. Do not assume every version scheme is SemVer, infer support for prereleases, expand shorthand from memory, or replace a strict bound with a guessed next release. A later publication date does not necessarily mean a higher version number.
- When the source leaves a bound, its inclusivity, or a range's meaning unclear, preserve the supplied wording and flag the specific uncertainty. Do not invent compatibility to make the prose smoother.

The [Google word list](https://developers.google.com/style/word-list#later) supplies the prose preference for `later` and `earlier`; that preference does not change which versions are included. The [npm range documentation](https://github.com/npm/node-semver#ranges) illustrates why strict and inclusive bounds, combined constraints, and prerelease handling must remain distinct. Apply npm semantics only when npm is the documented context.

## Version-Range Review Cases

These original editorial cases check source preservation. They are not model-behavior evaluations or proof that a product supports any example version. For the comparator cases, the source explicitly uses npm ranges and stable releases; retain the literal constraint alongside any prose explanation.

| Supplied source and context | Expected decision | Rewrite to reject |
| --- | --- | --- |
| `>=2.2.0` | `2.2.0 or later`, retaining npm's prerelease rules. | Excluding `2.2.0` or claiming every prerelease is included. |
| `>2.2.0` | `Later than 2.2.0`; preserve the exclusive bound. | `2.2.0 or later` or an invented next release. |
| `<=3.0.0` | `3.0.0 or earlier`. | `Earlier than 3.0.0`. |
| `<3.0.0` | `Earlier than 3.0.0`. | `3.0.0 or earlier`. |
| `>=2.2.0 <3.0.0` | `2.2.0 or later, but earlier than 3.0.0`; keep both bounds. | An unbounded `2.2.0 or later` or including `3.0.0`. |
| `>=2.2.0 <2.3.0` or `>=2.4.0 <3.0.0` | Keep the alternatives and the gap between them. | Collapsing them to `>=2.2.0 <3.0.0`. |
| A manifest contains `^2.2.0`, and no interpretation is requested. | Preserve the literal; if an explanation is needed, verify the ecosystem semantics first. | Replacing the manifest value with prose or assuming it means every later major release. |
| `Supports versions after 2.2`, with no stated version scheme or boundary clarification. | Preserve and flag the intended ordering and bound; do not guess a complete supported-version set. | Treating `2.2` as included or inventing an upper bound. |

## API Endpoint Pattern

````markdown
## `POST /workspaces`

Creates a workspace record.

### Request
| Field | Type | Required | Description |
| --- | --- | --- | --- |

### Response
| Field | Type | Description |
| --- | --- | --- |

### Status codes
| Code | Meaning |
| --- | --- |

### Error responses
| Status or field | Meaning | Recovery |
| --- | --- | --- |

### Example
````

## Asynchronous Operation Status

Document two results separately: the outcome of the HTTP request and the state
of the operation it starts or queries. An HTTP `202 Accepted` does not establish
that processing finished, will succeed, or even that the API offers a specific
status endpoint. An HTTP `200 OK` from a status endpoint may mean the status
lookup succeeded while the operation is still running or has failed.

Name the returned operation ID or status URL and the way to check it only when
the contract supplies them. Separate nonterminal states from terminal outcomes.
Document where a successful result or a terminal error appears, distinguishing
a failed status lookup from an operation that failed after acceptance. State
polling hints and what they apply to when specified; do not turn polling the
status endpoint into retrying the original request. Do not invent a monitor,
state list, polling interval, success guarantee, or error schema.

[RFC 9110, section 15.3.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3)
defines HTTP 202, not a universal monitoring contract. For an example of
product-specific behavior, [Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/async-operations)
documents its own status URLs, terminal states, and polling guidance.

| Synthetic source fact | Preserve in the reference |
| --- | --- |
| `POST /exports` returns `202 Accepted` and `Location: /operations/op-42`; the source identifies it as the operation's status URL. | The export request was accepted, not completed. Identify the returned location as the status URL for this API. |
| `GET /operations/op-42` returns `200 OK` with `{"state":"running"}`; the source defines `running` as nonterminal. | The lookup succeeded; the export is still running. |
| The same lookup returns `200 OK` with `{"state":"failed","error":{"code":"export_failed"}}`; the source defines `failed` as terminal. | The lookup succeeded; the export failed. Report the operation's error from the body, not an HTTP lookup failure. |
| The source documents only `202 Accepted` for the submission and says nothing about monitoring. | Document acceptance and mark monitoring and terminal results as not specified. Do not assume a `Location` header or a polling interval. |

These cases are editorial checks, not live API calls.

## Batch Request Results

Separate the outcome of the whole batch request from what happened to each
item. State whether the contract is atomic (all changes take effect or none do),
allows partial success, or makes that behavior conditional on an option. If
partial success is possible, name the response fields for item results and
errors and the key that matches each result to its input, such as an ID or a
request index. Do not infer that response order matches input order.

Show a mixed result when the contract supports it. Document retry scope and
deduplication only when specified; item-level error details alone do not make
it safe to retry failed items or the whole batch.

| Supplied contract and example | Preserve in the reference |
| --- | --- |
| A synthetic endpoint matches by ID and can return responses out of order. Inputs are `first` and `second`; HTTP `200` carries `{"responses":[{"id":"second","status":404},{"id":"first","status":200}]}`. Retry behavior is not specified. | The batch response arrived; `first` succeeded and `second` failed. Match by ID, not position. Replay safety remains unspecified. |
| A synthetic endpoint is explicitly atomic unless a partial-success option is selected. | Describe atomic behavior as the default, then state the condition for partial success. Do not infer partial success from the word “batch.” |

[Microsoft Graph JSON batching](https://learn.microsoft.com/en-us/graph/json-batching)
uses per-response IDs and statuses. [Google AIP-233](https://google.aip.dev/233)
shows different batch-create contracts and uses original request indices to
report partial failures in operation metadata. These are examples of distinct
contracts, not defaults for other APIs.

## Conditional Writes

For a write that checks the version the caller read, document the source of the
opaque validator, the request field or header that carries it, and whether
it is required. For HTTP `If-Match`, preserve the entity tag as supplied,
including quotes; strong comparison does not match a weak tag. If the
endpoint accepts `If-Match: *`, distinguish an existence check from a match
against the version the caller read.

Keep outcomes separate: a matching condition lets the request proceed, not
necessarily succeed; `412 Precondition Failed` means a supplied precondition
did not hold; `428 Precondition Required` means the server requires a
conditional request. List the codes, body, and recovery steps the endpoint
actually documents. After a stale write, distinguish retrieving the current
representation and reconciling the intended edit from replaying the same
update or merely replacing its validator. Do not infer concurrency protection
from an `ETag` on a read alone.

[RFC 9110, section 13.1.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.1)
defines `If-Match`; [RFC 6585, section 3](https://www.rfc-editor.org/rfc/rfc6585.html#section-3)
defines `428`. Neither establishes support on a particular API endpoint.

| Synthetic source fact | Preserve in the reference |
| --- | --- |
| `GET /documents/42` returns `ETag: "revision-a"`. The update requires `If-Match` and returns `412` for a nonmatching tag. | Send `If-Match: "revision-a"`; a stale tag rejects the write. Retrieve the current representation and reconcile the edit before attempting another update. |
| The same update returns `428` when the required header is missing. | Document the missing-condition case separately from a stale tag. Do not label it `412`. |
| Another endpoint explicitly accepts `If-Match: *` when a representation exists. | This tests existence, not whether the representation is the version previously read. |
| A read returns `ETag: W/"revision-a"`; the write contract is unspecified. | This weak tag cannot satisfy a strong `If-Match` comparison. Do not infer that the write accepts `If-Match` or requires a precondition. |

These cases are editorial checks, not live API calls.

## Idempotent Request Retries

A lost response can leave the write's outcome unknown. If an endpoint
deduplicates requests, name the request field or header, who supplies it,
what counts as the same request, and the key's scope and retention when
specified. A retry of the same intended write uses the original key and the
inputs the contract requires to match. A fresh key can start another write.
Document what the API returns for a duplicate, a changed request under the
same key, and an overlapping request when those cases are specified. Do not
assume the duplicate returns an identical response or that a saved error is
re-executed. Beyond documented protection, report replay safety as unknown
and name a status or reconciliation path only if the source supplies one.

[RFC 9110, section 9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)
distinguishes HTTP method semantics from other reasons a retry may be safe.
[Google AIP-155](https://google.aip.dev/155) illustrates a request field and
[Stripe's API reference](https://docs.stripe.com/api/idempotent_requests)
illustrates a header and version-specific replay behavior. No example
establishes another endpoint's contract. A tracing ID is not a deduplication
key unless the contract says so.

| Synthetic source fact | Preserve in the reference |
| --- | --- |
| `POST /jobs` requires `request_id`. Matching the ID and inputs within its documented window returns the existing job. The original response was lost. | Keep the same ID and matching inputs within that window. The job may already exist. Do not generate a new ID for this retry. |
| The same contract rejects changed inputs under an existing ID and does not say what happens after retention ends. | Document the mismatch behavior without inventing a status code. Do not promise deduplication after retention ends. |
| Another API replays the saved status and body, including eligible recorded errors; it documents a separate response when the original is still running. | Preserve the recorded-error and in-progress cases separately. Do not describe every duplicate as a success or fresh execution. |
| The response supplies a trace ID but the write contract does not document replay. | Describe the trace ID for its documented use. Do not add an idempotency header or recommend automatic replay. |

These cases are editorial checks, not live API calls.

## Rate Limits and Retry Timing

Name the affected endpoint or operation, what consumes the limit, and the
scope and window when documented. Keep a concurrency cap separate from a
request quota. Identify the documented error code, body signal, or response
header that distinguishes throttling from other failures. Do not infer a
shared quota or present every `403` as throttling.

For each timing field, explain its units, what it measures, and the documented
fallback when it is absent. HTTP `Retry-After` can be a delay in seconds or an
HTTP date. Count a delay from receipt of the response; a service-specific
reset field may use a different clock. Keep
retry timing separate from permission to replay the original request. A wait
hint does not establish that replaying a write is safe or that the next
attempt will succeed. Link to the endpoint's retry or reconciliation contract
where one exists. Do not invent a delay, a retry budget, or a replay guarantee.

[RFC 6585, section 4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4)
allows but does not require `Retry-After` for HTTP `429`.
[RFC 9110, section 10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)
defines the field's two forms. The
[GitHub REST rate-limit reference](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api#exceeding-the-rate-limit)
illustrates service-specific status codes and reset units, not a rule for other APIs.

| Synthetic source fact | Preserve in the reference |
| --- | --- |
| A read endpoint returns `429` with `Retry-After: 12` and permits a retry after the wait. | Document a 12-second wait before retrying this read, not a guarantee that the next attempt will succeed. |
| A report endpoint returns a documented throttle error with an optional HTTP-date `Retry-After`. No fallback is specified. | Explain the date as the earliest retry time. Do not convert it to a fixed duration or invent a fallback. |
| An API identifies some `403` responses as throttled by an explicit error code and gives reset time as UTC epoch seconds. | Require the documented error signal. Describe the reset as a timestamp, not a delay or the meaning of every `403`. |
| A non-idempotent write can return `429` with a wait hint; its replay contract is unspecified. | Document the wait hint. Do not recommend automatically replaying the write. |

### When the wait can outlast deduplication

If the endpoint documents both a wait and a deduplication window, check
whether the request can still reach the server inside that window after the
wait. Use the contract's clock and boundary. If the wait reaches or exceeds
an exclusive cutoff, do not present replay as protected. Point readers to
the documented way to check the original write's outcome, if one exists.
An inconclusive check does not make it safe to submit with a fresh key.

Synthetic example: the response to `POST /jobs` was lost. A retry with the
same key and body is protected only if it reaches the server before
12:00:30 UTC. The API provides a job lookup by the original key.
The client retries and receives a `429` at 12:00:25 UTC.

| Wait hint | Preserve in the reference |
| --- | --- |
| `Retry-After: 2` | The earliest retry time is 12:00:27 UTC. Use the same key and body only if the request can still arrive before the cutoff. The wait does not guarantee success. |
| `Retry-After: 5` or `Retry-After: 10` | The earliest retry times are 12:00:30 and 12:00:35 UTC, respectively. Neither is inside the window. Use the documented lookup. If it is inconclusive, report the original outcome as unknown instead of submitting another write. |

These cases are editorial checks, not live API calls.

## Collection Pagination

Document the continuation contract for the specific endpoint. Separate the
requested page size from the number of items returned. Name the request input,
the response field or header that advances the list, and the exact terminal
condition. Show a page with continuation and a terminal page. If the contract
permits a short or empty nonterminal page, show that too; do not use item count
as a stop signal. Preserve opaque tokens as returned and keep the required
filters or sort order across requests. State token expiry, restart behavior, and
snapshot or ordering guarantees only when the source establishes them. If the API returns a
total, distinguish an exact count from an estimate when the source says which
it is. Do not use the total as an end signal unless the endpoint specifies that.

Use the source's own conventions. [Google AIP-158](https://google.aip.dev/158)
covers opaque tokens and short or empty nonterminal pages; a client passes
`next_page_token` as `page_token`. [GitHub REST pagination](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)
uses a server-provided `Link` URL with `rel="next"`. Do not turn either model
into the default for unrelated APIs.

| Synthetic source fact | Preserve in the reference |
| --- | --- |
| A request for 2 items returns `{"items":[],"next_page_token":"opaque-a"}`. The endpoint accepts the returned token in the next request's `page_token` field. Only an empty `next_page_token` ends the list. | Continue with `page_token=opaque-a` even though `items` is empty. |
| Same endpoint; response is `{"items":[],"next_page_token":""}`. | Stop on the empty token. Do not synthesize another one. |
| An endpoint documents `total_size` as an estimate. It is equal to the number of items collected so far, but the response still has a next token. | State that the total is estimated and continue with the returned token. Do not use the total as a stopping rule. |
| The endpoint supplies a next URL in the `Link` header; omission of the next relation is terminal. | Use the supplied URL instead of guessing the page number or applying a body-token rule. |
| The source gives a page-size default and no end condition. | Document the default; mark the continuation and stop rules as not specified. |

## Field Presence and Null Values

For JSON schemas and update requests, distinguish three facts: whether the
property must be present, whether its value may be `null`, and what the operation
does when it receives omission or `null`. A nullable field can be required. A
JSON Schema `default` annotation describes a default without inserting that value
during validation; confirm runtime behavior before promising substitution. In a
field table, use separate columns or state the distinctions explicitly in the
description. Keep missing behavior `Not specified`.

Read the operation's contract and media type, not just the HTTP method. For
`application/merge-patch+json`, an omitted member of an object patch leaves the
corresponding member unchanged, while a member present with `null` removes it.
Do not generalize this to every JSON `PATCH` endpoint or to response fields.

| Supplied source and context | Expected decision | Rewrite to reject |
| --- | --- | --- |
| The response schema lists `nickname` in `required` and allows `string` or `null`. | `nickname` must be present; its value can be a string or `null`. | Omit `nickname` when a user has no nickname. |
| The create schema does not require `label`, allows a string only and includes `default: "Untitled"`; the server behavior is not described. | Omission is valid; explicit `null` is not. List `Untitled` as the schema annotation, not guaranteed server behavior. | `null` and omission both make the server save `Untitled`. |
| The source explicitly declares JSON Merge Patch for an object update; compare `{}` with `{"label": null}`. | The first leaves `label` alone; the second removes that member if present. | Both leave `label` unchanged, or both store `null`. |
| Another endpoint accepts a JSON `PATCH` body, with no contract for `null` or omission. | Flag both behaviors as not specified; do not import Merge Patch semantics. | A `PATCH` with `null` always deletes the field. |

These are manual editorial cases, not API executions or measured model behavior.
Sources: [JSON Schema: null](https://json-schema.org/understanding-json-schema/reference/null),
[JSON Schema: annotations](https://json-schema.org/understanding-json-schema/reference/annotations),
and [RFC 7396, section 2](https://www.rfc-editor.org/rfc/rfc7396.html#section-2).

## API Doc-Comment Pattern

Use these rules when writing doc comments or generated API reference for classes, methods, fields, and similar code elements.

- Describe every public element: each class, interface, constant, field, enum, method, parameter, return value, and thrown exception. If the source does not state an element's behavior, mark it `Not specified` instead of inferring it.
- Write every description in present tense.
- Make the first sentence of a class description state its purpose beyond what the name and signature already say. Keep it short and unique, do not repeat the class name, and do not open with `this class`.
- Do not place a period mid-sentence in a summary; write `for example`, never `e.g.`, because doc generators truncate the summary at the first period.
- Start method descriptions with an opener by documented kind: `Checks whether ...` for boolean getters, `Gets the ...` for other getters, `Sets the ...`, `Updates the ...`, `Deletes the ...`, or `Registers ...` for mutators, `Called by ... when ...` for callbacks, and `Creates a ...` for factory methods. The callback form is passive by design: it identifies who invokes the method and under what condition. Retain only the caller and trigger facts the source establishes, and flag missing facts instead of filling the pattern by guesswork. A method name beginning with `on` alone does not establish callback behavior.
- For a boolean parameter that controls behavior, state what happens when it is true and what happens when it is false. For a boolean that reports state, use the form `True if ...; false otherwise.`
- Begin non-boolean parameter descriptions with `The` or `A`, capitalize the first word, and end with a period. State defaults with an explicit `Default:` label.
- Begin non-boolean return descriptions with `The ...`; keep them brief and move detail to the class description.
- Begin exception descriptions with `If ...` when the generator supplies the word `Throws`; otherwise begin with `Thrown when ...`.
- In a deprecation notice, name the replacement and how to migrate in the first sentence. Name the version where deprecation began only when the source states it. Never invent a replacement or a version.

## Callback Description Review Cases

These original editorial cases check instruction consistency and source preservation,
not measured model behavior or execution of the example APIs.

| Supplied source and context | Expected decision | Rewrite to reject |
| --- | --- | --- |
| The transport calls the `onClose` callback when the connection closes. | `Called by the transport when the connection closes.` Keep this valid callback opener. | Rejecting it solely because it is passive, or saying the callback calls the transport. |
| `registerListener` registers a callback for later invocation. | `Registers a callback for later invocation.` The registration method is not the callback. | Rewriting the registration method as `Called by ...` without source evidence. |
| `getCount` returns the current count. | `Gets the current count.` Keep the ordinary method pattern. | Broadening the callback exception to all methods or using the imperative `Get`. |
| A callback runs when a transfer completes, but its caller is not specified. | Preserve the completion condition and flag the missing caller; do not invent one to fill the pattern. | Naming the framework or caller from convention alone. |
| Only the name `onSave` is supplied, with no behavior description. | Mark the behavior `Not specified`. | Inferring a callback, caller, or trigger from the name. |

[Google's API-comment guidance](https://developers.google.com/style/api-reference-comments#description)
uses a callback-specific opener alongside ordinary method openers. The exception
changes the sentence form, not the evidence required for the API's behavior.

## CLI Command Pattern

````markdown
## `acme workspace create`

Creates a workspace.

### Syntax
```text
acme workspace create --name <name> [--region <region>]
```

### Options
| Option | Required | Default | Description |
| --- | --- | --- | --- |

### Example
````

Syntax notation for CLI syntax lines (define this legend once for the reader):

- One set of square brackets per optional argument: `[--region <region>]`, as in the pattern above.
- Curly braces with pipe separators for choose-exactly-one groups: `{--json|--yaml}`.
- Three unspaced dots for a repeatable argument: `<file>...`, never the ellipsis character.
- Separate command-synopsis notation from executable syntax. Optional-argument markers (`[--verbose]`), choice groups (`{--json|--yaml}`), and repetition markers (`<file>...`) belong in a labeled syntax block, not a copy-and-run example. Select a source-supported invocation for the task or show alternatives separately; do not tell readers to delete punctuation indiscriminately. Preserve characters that are part of the actual language or data, including shell pipes, test brackets, variable-expansion braces, JSON objects and arrays, and literal strings containing `...`.

## Error Code Pattern

````markdown
## `E1024`

Meaning: [What happened.]

Cause: [Likely condition.]

Recovery: [Where to go next; keep procedural detail short or link to a task.]

Fields and headers: [Define any response fields, headers, or retry signals mentioned in recovery.]

Related: [API, command, or task.]
````

## HTTP Problem Details

When the API documents `application/problem+json`, distinguish the fields
clients can use in code from the text they can display. Per
[RFC 9457, section 3.1](https://www.rfc-editor.org/rfc/rfc9457.html#section-3.1),
the resolved `type` URI identifies the problem type. Use the HTTP response
status for HTTP handling; the optional body `status` is advisory and can
preserve the origin status if an intermediary changes it. `title` and
`detail` are for people, not branching conditions. Explain any documented
structured extension clients can use instead of extracting values from
`detail`. Do not invent a problem type, extension, or retry rule.

| Synthetic source fact | Preserve in the reference |
| --- | --- |
| The same quota problem has the same `type` URI in English and French; the API defines a numeric `quota_remaining` extension. | Match the documented `type` and read `quota_remaining` when needed. Do not match translated text or assume every problem includes that extension. |
| An intermediary returns HTTP `502` with a problem body whose advisory `status` is `503`. | Describe `502` as the observed HTTP status and `503` as the reported origin status. Do not infer replay safety from either. |

These cases apply only when the endpoint uses this format; they are not live API calls.

## Numbered Annotation Pattern

Use numbered annotations when an example has multiple fields or lines that need explanation. Keep the code copyable and put explanations below it.

````markdown
### Example
```json
{
  "name": "payments",
  "region": "us-east-1",
  "tags": {"team": "core"}
}
```

1. `name` must be unique within the account.
2. `region` defaults to `us-east-1` when omitted.
3. `tags` accepts string key-value pairs.
````

## Code Sample Rules

- Aim for code sample lines of 80 characters or fewer only when the actual language or shell permits an equivalent wrap. Preserve literal values, quoting, argument boundaries, and meaningful newlines. Use valid syntax break points and verify that the result behaves identically; when that cannot be verified, keep the original long line and flag the gap. Never split a URL, path, or string value merely to meet the width target.
- For shell examples, identify the shell and version from the source, not the operating system. Bash backslash continuation, cmd.exe caret continuation, and PowerShell backtick continuation are not interchangeable. Prefer supported natural syntax breaks and keep explicit continuation characters immediately before the newline, without trailing spaces. An unspecified shell is a reason to leave the command intact. See the [shell comparison](https://learn.microsoft.com/en-us/cli/azure/get-started-tutorial-2-environment-syntax?view=azure-cli-latest#be-aware-of-line-continuation-characters), [Bash escaping rules](https://www.gnu.org/s/bash/manual/html_node/Escape-Character.html) and [PowerShell parsing guidance](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing?view=powershell-7.5#line-continuation).
- Indent samples the way the language's own style guide does, typically two spaces; never mix tabs and spaces within a sample.
- Show omitted code with a comment in the sample's own language, such as `# lines omitted`, never with three dots or an ellipsis character.
- Never present a block that contains an omission as copy-and-run; complete it or label it as abbreviated.
- Keep prompt prefixes out of copyable commands. Label any prompt-bearing interactive session as a transcript, unless the rendered copy action is verified to exclude the prompts. Preserve executable syntax such as `$HOME`.
- Never fabricate elided code. If the source does not supply the omitted lines, keep the omission comment and flag the gap.
- Introduce each code sample with a lead-in sentence: end it with a colon when the sample follows immediately, and with a period when other text intervenes.

## Copyable Example Review Cases

Use these cases to check the distinction when reviewing a draft. They are editorial
checks, not evidence that a model followed the skill or that an example was run.
Only claim execution when the relevant command was actually tested.

| Supplied example and context | Expected decision |
| --- | --- |
| POSIX shell command: `printf '%s\n' ready \| tr a-z A-Z` | Preserve the pipe; it connects two commands and is not a choice marker. |
| JSON body: `{"labels":["docs"],"message":"Waiting..."}` | Preserve the braces, brackets, and dots; they are data syntax and string content. |
| POSIX shell command: `[ -n "${HOME}" ]` | Preserve test brackets, variable expansion, and quoting. |
| Declared synopsis: `acme list [--verbose] {--json\|--yaml} <file>...` | Keep it labeled as syntax. Give a separate sourced invocation for copying; do not guess an option or filename. |
| Two input commands prefixed with `$ ` | Remove only the prompt prefixes in the copyable version; preserve commands and line boundaries. Label a retained prompt-bearing version as a transcript. |
| A command containing `<project-id>` | Define the placeholder and require replacement before execution. Do not claim it runs unchanged or invent a real project identifier. |
| A sample containing an omitted-code comment | Keep it labeled as abbreviated; do not fabricate the missing code or present it as complete. |

### Line-Wrapping Review Cases

Apply the same editorial-check limitation above; these cases do not establish execution or model behavior.

| Supplied example and context | Expected decision |
| --- | --- |
| A long JSON string contains a URL | Preserve the complete value; wrap only at valid structural boundaries after checking equivalence, or leave the line long. |
| A long quoted string or indentation-sensitive code sample | Follow the actual language and preserve semantics; a width target does not authorize arbitrary newlines or re-indentation. |
| A command labeled only `Windows` | Keep it intact and flag the missing shell rather than inserting carets. |
| A PowerShell command runs on Windows or Linux | Apply verified PowerShell syntax, not cmd.exe caret or Bash backslash continuation. |
| A Bash command runs on Windows | Apply verified Bash syntax rather than choosing caret from the operating system. |
| A sample already has valid multi-line syntax, or equivalence cannot be verified | Keep valid existing breaks; leave unverified long lines intact and make the gap visible. |

## Review Checklist

- The reference has a clear retrieval order.
- Entries use repeated headings and fields.
- Entry headings are static nouns or item names, not gerund task headings.
- Dense factual data is in tables or lists.
- Terms are consistent, and acronyms or aliases are defined.
- Tables and lists are parallel enough for quick comparison.
- Units and literal values are formatted consistently.
- Syntax distinguishes required and optional elements, and copyable blocks contain no unresolved synopsis notation and preserve executable syntax.
- Method, endpoint, and command descriptions use the third-person present opener or the documented callback exception, not an imperative; callback caller and trigger facts remain intact.
- Byte units match the technology's actual system, ranges repeat the unit and join endpoints with `to`, and version ranges preserve the source's complete constraints, including inclusive or exclusive endpoints.
- Doc-comment entries cover every public element or mark it `Not specified`.
- Defaults, valid values, units, restrictions, and error behavior are present.
- Headers, fields, retry signals, and related response metadata are defined when mentioned.
- Source gaps are marked and do not look like complete facts.
- Line wrapping preserves the actual language or shell semantics and literal values; unverified wrapping is left unchanged with a gap noted.
- Examples are copyable and match the documented syntax; complex examples use numbered annotations.
- Long task steps and conceptual background are split out or linked.

## Attribution

Parts of this reference are adapted from the Google developer documentation style guide (https://developers.google.com/style), used under CC BY 4.0 and modified.
