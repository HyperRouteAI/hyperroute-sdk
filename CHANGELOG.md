# Changelog

## 0.1.0 — Unreleased

- Breaking change for preview clients. Recommendations now report `p_beats_runner_up`.
  Preferred tools and the native baseline use confidence thresholds. See the
  [migration guide](docs/recommendations.md#confidence-fields).

- Python synchronous and asynchronous clients.
- TypeScript and JavaScript client for Node.js.
- Recommendation, execution, feedback, account, credentials, preferences, and tool-management APIs.
- Recommendation polling and server-sent events.
- `instruction` on recommendations that point to your own agent: the evaluated prompt, search budget, tools, and alternative configurations.
- `run`: several lookups in one call, each routed on its own and acted on; fallback to the next ready tool when the best fails; reports owed from earlier runs carried in the same call, and a `useless` or `blocked` report reopens the item, and a `blocked` report on a `do_yourself` item reopens it too, ending in `no_tool`; `resend` asks for a step again when its query is no longer held; a report on an item no longer kept gets its own line; runs are kept 24 hours; report reason `declined` (the caller chose not to use it) reopens a `do_yourself` item like `blocked` and never counts against a tool; a report may carry `satisfied`, the user's own thumbs up or down. A `blocked` report, on `run` or `report_outcome`, may carry `error_text`, the error message the tool gave. `run` is limited per account by items routed (HTTP 429 with `Retry-After`). `ranking` returns the stored ranking behind a run item.
- `better` on `run` items: when the best tool needs a key you haven't connected, the item carries on with the best tool you can use and `better` names the stronger one, its gap and its connect steps. `needs_key` now means nothing usable can do the item.
- `adapted_query` on execution responses may be null when the tool takes the query as given.
- `connect_mode`, `connect_note` and `fields` on `OnboardInfo`. `onboard` takes `values` for a tool that needs several values, and answers 409 for one that connects by OAuth or runs where HyperRoute cannot use them.
- Typed requests, response metadata, structured errors, configurable timeouts, and optional GET retries.
- OpenAPI contract, examples, package checks, and release workflows.
