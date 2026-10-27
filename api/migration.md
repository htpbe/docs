# Migrating to 2.47.0

Changes to the API's responses and error codes in version 2.47.0, compared with 2.44.7, the previous version in service. No endpoint, field, verdict or marker id was removed or renamed. The changes below can still break a strictly typed client, so check your integration against each of them.

## Two fields can be `null`

`xref_count` ([`GET /result/{id}`](result.md)) and `has_incremental_updates` ([`GET /result/{id}`](result.md) and [`GET /checks`](checks.md)) can now be `null`. `null` means the value could not be established for that document, or was not recorded for an older check. Earlier versions returned `0` or `false` in those cases, so results of older checks can show `null` too.

- Model both fields as nullable. The OpenAPI document declares them as `["integer", "null"]` and `["boolean", "null"]`.
- A `null` value is not a finding and says nothing about whether the document was changed.

## Two new `status_reason` values

An `inconclusive` result can carry `status_reason` `analysis_incomplete` or `visible_signature_origin` (see [`GET /result/{id}`](result.md)).

- `analysis_incomplete` means the check could not be completed in full. Such a result is never a clean result, and it uses a credit or quota like any other delivered result.
- If you deserialise `status_reason` into a closed enum, add both values, and treat any value you do not recognise as `inconclusive`.

## Timeouts return `analysis_timeout`

An analysis that does not finish within its time limit returns `422` with code `analysis_timeout` instead of `invalid_pdf` (see [Analysis Timeout](analyze.md#analysis-timeout)). The body keeps its shape (`error`, `code`, `details`). No result is stored and no credit or quota is used.

- Unlike `invalid_pdf`, a timeout can succeed on retry: wait about a minute and retry with backoff.
- Treat any error code you do not recognise as a failed request.

## `creator` and `producer` can be shortened

`creator` and `producer` can be shortened copies of a longer value. The required boolean fields `creator_truncated` and `producer_truncated` are `true` when that happens. The `tool`, `creator` and `producer` filters of [`GET /checks`](checks.md) match the stored, possibly shortened value.

## Smaller changes

- URLs with embedded credentials (`https://user:pass@…`) are rejected with `400 invalid_url_format`.
- `5xx` error bodies include a `request_id`. Quote it when you contact support.
- `429 server_at_capacity` is also returned when your account already holds its share of the analysis queue, counted across all of its API keys, so your account can receive it while other accounts are served (see [429 Too Many Requests](analyze.md#429-too-many-requests)). Retry handling is unchanged.
- A file whose internal structure cannot be read returns `422 invalid_pdf` instead of `500`. An analysis that is stopped by a fault on our side also returns `422 invalid_pdf`. In both cases no result is stored and no credit or quota is used (see [Unreadable Document Structure](analyze.md#unreadable-document-structure) and [Analysis Interrupted](analyze.md#analysis-interrupted)). Do not retry either unchanged.
- `details` on `invalid_pdf` and `download_failed` errors is a fixed string. Do not parse it; branch on `code`.
- `pdf_version` can be an empty string, and counters and flags can be `0` or `false` placeholders, on an `inconclusive` result with `status_reason` `analysis_incomplete` (see [`GET /result/{id}`](result.md)).
- Some documents can return a different verdict, list of findings, confidence or `status_reason` than an earlier version returned. If a result issued earlier matters to you, re-submit the document.
