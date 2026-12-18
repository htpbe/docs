# GET /api/v1/checks

Retrieve a paginated list of all your PDF check results with flexible filtering options. This endpoint provides raw data access for custom analytics, exports, and advanced reporting.

## Endpoint

```
GET https://api.htpbe.tech/v1/checks
```

## Authentication

This endpoint requires API key authentication via the `Authorization` header.

```http
Authorization: Bearer YOUR_API_KEY
```

## Data Isolation

**Important:** Results include **only your checks**, not other clients' data. Each API client sees only their own check history, ensuring complete data privacy.

---

## Request

### Headers

| Header          | Type   | Required | Description                                                                                                                                                                                                                                                                |
| --------------- | ------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Authorization` | string | **Yes**  | Bearer token with your API key (`Bearer htpbe_live_...` or `Bearer htpbe_test_...`). The `Bearer` prefix is recommended but optional — sending the raw key directly is also accepted, but only if the key starts with `htpbe_` (e.g., `Authorization: htpbe_live_sk_...`). |

### Query Parameters

| Parameter   | Type    | Required | Description                                                                              |
| ----------- | ------- | -------- | ---------------------------------------------------------------------------------------- |
| `limit`     | integer | No       | Number of results per page (1-500). Default: `100`                                       |
| `offset`    | integer | No       | Number of results to skip for pagination. Default: `0`                                   |
| `tool`      | string  | No       | Filter by tool name (matches Creator OR Producer). Case-sensitive, exact match.          |
| `creator`   | string  | No       | Filter by Creator tool only. Case-sensitive, exact match.                                |
| `producer`  | string  | No       | Filter by Producer tool only. Case-sensitive, exact match.                               |
| `status`    | string  | No       | Filter by verdict: `intact`, `modified`, or `inconclusive`. Omit to return all.          |
| `from_date` | integer | No       | Unix timestamp (seconds). Return checks performed on or after this date (`check_date`).  |
| `to_date`   | integer | No       | Unix timestamp (seconds). Return checks performed on or before this date (`check_date`). |

#### Query Parameter Details

##### Pagination Parameters

**`limit`**

- Range: 1-500
- Default: 100
- Use smaller values (50-100) for faster responses
- Use larger values (500) for bulk exports

**`offset`**

- Default: 0
- Use with `limit` for pagination
- Example: `limit=100&offset=200` returns results 201-300

##### Filter Parameters

**`tool`** (Broad Filter)

- Matches if tool name appears as **either** Creator **or** Producer
- Example: `tool=Adobe PDF Library 15.0` finds PDFs where this tool was Creator OR Producer
- Use this when you don't care about the role

**`creator`** / **`producer`** (Specific Filters)

- Match only specific roles
- Example: `creator=Microsoft Word for Microsoft 365` finds only PDFs created in Word
- Can combine: `creator=Word&producer=Adobe PDF Library` finds Word docs converted with Adobe

All three filters are exact matches against the **stored** value. When `creator_truncated` / `producer_truncated` is `true`, the stored value is only its beginning, so a filter given the full text will not match it – only the stored prefix will.

**`status`**

Exact match on the verdict field. Accepts one value:

- `intact` — no structural evidence of modification
- `modified` — forensic evidence of post-creation modification found (includes consumer software documents where modification was detected)
- `inconclusive` — no modification was established, and the check cannot confirm the document is unchanged: either it belongs to a class anyone can create, reprocess, fill in, or scan from scratch, or its history after creation could not be established, or it carries a visible signature that the check cannot confirm as unchanged, or the check could not be completed in full. `GET /result/{id}` returns the specific cause in `status_reason`

Omit to return all checks regardless of verdict.

**`from_date`** / **`to_date`**

- Unix timestamps in seconds
- Filters by `check_date` — when the analysis was performed
- Example: `from_date=1735689600` = checks submitted on/after Jan 1, 2025
- Use together for date ranges

### Example Requests

#### Basic Usage - Get First Page

```bash
curl 'https://api.htpbe.tech/v1/checks?limit=100&offset=0' \
  -H "Authorization: Bearer htpbe_live_sk_1234567890abcdef"
```

#### Filter by Tool

```bash
# Find all checks involving Adobe PDF Library (as Creator OR Producer)
curl 'https://api.htpbe.tech/v1/checks?tool=Adobe%20PDF%20Library%2015.0&limit=500' \
  -H "Authorization: Bearer htpbe_live_sk_1234567890abcdef"
```

#### Filter by Verdict

```bash
# Get only confirmed modified PDFs
curl 'https://api.htpbe.tech/v1/checks?status=modified&limit=200' \
  -H "Authorization: Bearer htpbe_live_sk_1234567890abcdef"

# Get inconclusive checks (any cause — see GET /result/{id} status_reason)
curl 'https://api.htpbe.tech/v1/checks?status=inconclusive&limit=200' \
  -H "Authorization: Bearer htpbe_live_sk_1234567890abcdef"
```

#### Filter by Date Range

```bash
# Get checks submitted in February 2026
curl 'https://api.htpbe.tech/v1/checks?from_date=1738368000&to_date=1740960000' \
  -H "Authorization: Bearer htpbe_live_sk_1234567890abcdef"
```

#### Complex Filter Combination

```bash
# Modified Word documents from January 2026
curl 'https://api.htpbe.tech/v1/checks?creator=Microsoft%20Word%20for%20Microsoft%20365&status=modified&from_date=1735689600&to_date=1738368000' \
  -H "Authorization: Bearer htpbe_live_sk_1234567890abcdef"
```

#### JavaScript / TypeScript

```javascript
// Node.js / TypeScript
const apiKey = process.env.HTPBE_API_KEY;

// Paginate through all checks
async function getAllChecks() {
  let allChecks = [];
  let offset = 0;
  const limit = 500;
  let hasMore = true;

  while (hasMore) {
    const response = await fetch(
      `https://api.htpbe.tech/v1/checks?limit=${limit}&offset=${offset}`,
      {
        headers: { Authorization: `Bearer ${apiKey}` },
      }
    );

    const result = await response.json();
    allChecks.push(...result.data);
    hasMore = result.has_more;
    offset += limit;
  }

  return allChecks;
}

// Get all checks and filter for specific tool
const checks = await getAllChecks();
const adobeChecks = checks.filter(
  (c) => c.creator === 'Adobe PDF Library 15.0' || c.producer === 'Adobe PDF Library 15.0'
);
```

#### Python

```python
# Python
import requests
import os

api_key = os.getenv('HTPBE_API_KEY')

def get_all_checks(filters=None):
    """Retrieve all checks with optional filters"""
    all_checks = []
    offset = 0
    limit = 500
    has_more = True

    while has_more:
        params = {'limit': limit, 'offset': offset}
        if filters:
            params.update(filters)

        response = requests.get(
            'https://api.htpbe.tech/v1/checks',
            params=params,
            headers={'Authorization': f'Bearer {api_key}'}
        )

        page = response.json()
        all_checks.extend(page['data'])
        has_more = page['has_more']
        offset += limit

    return all_checks

# Example: Get all modified PDFs
modified_pdfs = get_all_checks({'status': 'modified'})

# Example: Get modified PDFs from specific tool
risky_adobe = get_all_checks({
    'tool': 'Adobe PDF Library 15.0',
    'status': 'modified'
})
```

---

## Response

### Success Response (200 OK)

Returns a paginated list of check results with metadata for navigation.

#### Response Structure

```typescript
{
  data: Array<Check>;
  total: number;
  limit: number;
  offset: number;
  has_more: boolean;
}
```

#### Response Fields

##### `data`

- **Type:** `Array<Check>` (array of check objects)
- **Always Present:** Yes (can be empty array)
- **Max Length:** Equals `limit` parameter (or less on last page)
- **Description:** Array of PDF check results
- **Empty When:** No checks match the filters, or offset is beyond total results
- **Note:** Test API keys (`htpbe_test_...`) always return an empty `data` array with `total: 0`. Test keys return deterministic synthetic check IDs from `/analyze`, but synthetic results are not stored as checks and never appear in check history.

##### `total`

- **Type:** `number` (integer)
- **Always Present:** Yes
- **Range:** `0` and higher
- **Description:** Total number of checks matching the filters (not just this page)
- **Example:** `1250` = 1,250 total checks match your filters
- **Usage:** Use to calculate total pages: `Math.ceil(total / limit)`

##### `limit`

- **Type:** `number` (integer)
- **Always Present:** Yes
- **Range:** `1` to `500`
- **Description:** Echo of the `limit` query parameter (or default 100)
- **Usage:** Confirms how many results were requested per page

##### `offset`

- **Type:** `number` (integer)
- **Always Present:** Yes
- **Range:** `0` and higher
- **Description:** Echo of the `offset` query parameter (or default 0)
- **Usage:** Current position in the result set

##### `has_more`

- **Type:** `boolean`
- **Always Present:** Yes
- **Description:** Whether there are more results beyond this page
- **Calculation:** `offset + length(data) < total`
- **Usage:** Use in pagination loops to know when to stop
- **Example:**
  - `true` = more pages available, continue pagination
  - `false` = this is the last page, stop pagination

---

### Check Object Structure

Each item in the `data` array has the following structure:

```typescript
{
  // Identification
  id: string;
  filename: string;
  check_date: number | null;

  // Verdict
  status: 'intact' | 'modified' | 'inconclusive';
  metadata_completeness_score: number;

  // Tools
  creator: string | null;
  producer: string | null;
  creator_truncated: boolean;
  producer_truncated: boolean;

  // File Properties
  file_size: number;
  page_count: number;
  pdf_version: string | null;

  // Dates (Unix timestamps)
  creation_date: number | null;
  modification_date: number | null;

  // Features
  has_javascript: boolean;
  has_digital_signature: boolean;
  has_embedded_files: boolean;
  has_incremental_updates: boolean | null;

  // Structure
  update_chain_length: number;
  object_count: number;

  // Responsible-use guardrail (always present)
  usage_caution: {
    safe_for_automated_adverse_decision: false;
    recommended_action: 'route_to_human_review' | 'request_from_issuer' | 'no_action';
    message: string;
  }
}
```

### Check Object Fields

#### Identification Fields

##### `id`

- **Type:** `string` (UUID v4)
- **Always Present:** Yes
- **Format:** `xxxxxxxx-xxxx-4xxx-xxxx-xxxxxxxxxxxx`
- **Example:** `"a3f5c9d2-1360-48a2-b389-abb346f85d04"`
- **Usage:** Unique identifier for this check. Pass to `GET /api/v1/result/{id}` to retrieve full analysis details.

##### `filename`

- **Type:** `string`
- **Always Present:** Yes
- **Description:** Filename of the uploaded PDF
- **Example:** `"invoice-2024-01.pdf"`
- **Note:** User-provided, not validated

##### `check_date`

- **Type:** `number | null` (Unix timestamp in seconds)
- **Can Be Null:** Yes (null for legacy records missing a check date)
- **Description:** When this PDF was analyzed
- **Example:** `1738368000` = February 1, 2026, 00:00:00 UTC
- **Convert:** JavaScript: `new Date(check_date * 1000).toISOString()`
- **Usage:** Sort checks by analysis date, filter by submission time

---

#### Verdict Fields

##### `status`

- **Type:** `"intact" | "modified" | "inconclusive"`
- **Always Present:** Yes
- **Description:** Verdict for this check. Priority: `modified > inconclusive > intact`
- **Values:**
  - `"modified"` = forensic evidence of post-creation modification found; takes priority over origin type — a modified Word document is still `modified`
  - `"inconclusive"` = no modification was established and the check cannot confirm the document is unchanged — it belongs to a class anyone can create, reprocess, fill in, or scan from scratch (Word, LibreOffice, online document platforms, scans, completed forms, etc.), or its history after creation could not be established, or it carries a visible signature that the check cannot confirm as unchanged, or the check could not be completed in full; `GET /result/{id}` returns the specific cause in `status_reason`
  - `"intact"` = no structural evidence of modification
- **Note:** For full verdict details (`modification_markers`, `modification_confidence`, `status_reason`), retrieve via `GET /api/v1/result/{id}`

##### `metadata_completeness_score`

- **Type:** `number` (integer)
- **Always Present:** Yes
- **Range:** `0` to `100`
- **Description:** How complete the document’s descriptive metadata is. Descriptive only – neither a low nor a high score is by itself evidence for or against modification. Use `status` (and `modification_markers` via `GET /api/v1/result/{id}`) for the verdict.

---

#### Tool Fields

##### `creator`

- **Type:** `string | null`
- **Can Be Null:** Yes
- **Description:** Software that created the original document
- **Examples:**
  - `"Microsoft Word for Microsoft 365"`
  - `"Adobe InDesign CC"`
  - `"LibreOffice Writer"`
  - `"Google Docs"`
  - `null` - No value is reported
- **Usage:** Understand document origin, identify workflows
- **May be a prefix:** see `creator_truncated`.

##### `producer`

- **Type:** `string | null`
- **Can Be Null:** Yes
- **Description:** Software that generated the final PDF file
- **Examples:**
  - `"Adobe PDF Library 15.0"`
  - `"Microsoft: Print To PDF"`
  - `"PDFKit"`
  - `"iText 7.0.0"`
  - `null` - No value is reported
- **Usage:** See which software the file reports as its producer
- **May be a prefix:** see `producer_truncated`.

##### `creator_truncated`

- **Type:** `boolean`
- **Can Be Null:** No (always present)
- **Description:** `true` when `creator` is only the beginning of a longer value, returned as a bare prefix with no ellipsis. `false` means the value was not shortened; results stored before this field existed were never shortened and can be longer than current ones.
- **Note:** Only the stored and returned copy is shortened, and detection never uses it. Never display or compare a truncated value as if it were the complete field.

##### `producer_truncated`

- **Type:** `boolean`
- **Can Be Null:** No (always present)
- **Description:** `true` when `producer` is only the beginning of a longer value, returned as a bare prefix with no ellipsis. `false` means the value was not shortened; results stored before this field existed were never shortened and can be longer than current ones.
- **Note:** Only the stored and returned copy is shortened, and detection never uses it. Never display or compare a truncated value as if it were the complete field.

---

#### File Property Fields

##### `file_size`

- **Type:** `number` (integer, bytes)
- **Always Present:** Yes
- **Range:** `0` to `10485760` (0 only for legacy records predating this field; newly analyzed files always have a value ≥ 1)
- **Description:** PDF file size in bytes
- **Example:** `524288` = 512 KB
- **Convert to KB:** `file_size / 1024`
- **Convert to MB:** `file_size / 1024 / 1024`

##### `page_count`

- **Type:** `number` (integer)
- **Always Present:** Yes
- **Range:** `0` and higher (`0` when the value could not be measured – a legacy record or an incomplete analysis)
- **Description:** Number of pages in the PDF
- **Example:** `15` = 15-page document
- **Usage:** Document size and complexity

##### `pdf_version`

- **Type:** `string | null`
- **Can Be Null:** Yes (legacy records)
- **Description:** PDF version declared in the file header
- **Examples:** `"1.7"`, `"1.4"`, `"2.0"`
- **Special Values:** `"unknown"` when the header declares no version; `""` when the file structure could not be read; `null` for legacy records
- **Usage:** Identify old PDFs, technology compatibility

---

#### Date Fields (Unix Timestamps)

##### `creation_date`

- **Type:** `number | null` (Unix timestamp in seconds)
- **Can Be Null:** Yes (if PDF lacks CreationDate)
- **Description:** When the PDF was originally created (from metadata)
- **Example:** `1735689600` = January 1, 2025, 00:00:00 UTC
- **Convert:** JavaScript: `new Date(creation_date * 1000).toISOString()`
- **Note:** Can be forged or missing

##### `modification_date`

- **Type:** `number | null` (Unix timestamp in seconds)
- **Can Be Null:** Yes (if PDF lacks ModDate)
- **Description:** When the PDF was last modified (from metadata)
- **Example:** `1738368000` = February 1, 2026, 00:00:00 UTC
- **Note:** Read from embedded metadata, which any software can write; it can be forged or missing. Do not derive a verdict by comparing it with `creation_date` – date findings are reported in `status` (and `modification_markers` via `GET /api/v1/result/{id}`).

---

#### Feature Fields (Booleans)

##### `has_javascript`

- **Type:** `boolean`
- **Always Present:** Yes
- **Description:** Whether PDF contains embedded JavaScript code
- **Values:**
  - `true` = JavaScript present (potential security risk)
  - `false` = No JavaScript detected
- **Security Note:** JavaScript can be used for malicious purposes

##### `has_digital_signature`

- **Type:** `boolean`
- **Always Present:** Yes
- **Description:** Whether PDF contains digital signatures
- **Values:**
  - `true` = Digitally signed
  - `false` = Not signed
- **Note:** Signature validity is NOT checked (only presence)
- **Cross-reference:** Whether the verdict involves the signature is reported in `modification_markers` via `GET /api/v1/result/{id}`.

##### `has_embedded_files`

- **Type:** `boolean`
- **Always Present:** Yes
- **Description:** Whether PDF contains embedded file attachments
- **Values:**
  - `true` = Has attachments (potential security risk)
  - `false` = No attachments
- **Security Note:** Attachments can hide malware

##### `has_incremental_updates`

- **Type:** `boolean | null`
- **Always Present:** Yes
- **Description:** Whether the file contains incremental update sections
- **Null:** The number of revisions in the file could not be established, or was not recorded for this check (older records). `null` is not `false`.
- **Note:** Many legitimate workflows produce incremental updates, and their absence is not evidence that the document is unmodified.

---

#### Structure Fields

##### `update_chain_length`

- **Type:** `number` (integer)
- **Always Present:** Yes
- **Range:** `0` and higher (`0` when the value could not be measured – a legacy record or an incomplete analysis)
- **Description:** Length of the file’s update chain
- **Example:** `3`
- **Note:** Reported for transparency; the value alone does not determine the verdict – see `status`.

##### `object_count`

- **Type:** `number` (integer)
- **Always Present:** Yes
- **Range:** `0` and higher (`0` when the value could not be measured – a legacy record or an incomplete analysis)
- **Description:** Total number of internal PDF objects (pages, fonts, images, etc.)
- **Example:** `834` = 834 internal objects
- **Usage:** Measure document complexity

---

##### `usage_caution`

- **Type:** `object`
- **Always Present:** Yes
- **Description:** In-contract responsible-use guardrail (same shape as on `GET /result/{id}`). A structural verdict must never be the sole basis for an automatic adverse decision against a person. `safe_for_automated_adverse_decision` is always `false`; `recommended_action` is `"route_to_human_review"` for `modified`, `"request_from_issuer"` for `inconclusive` (the check could not confirm integrity — not proof of fraud), or `"no_action"` for `intact`.

---

### Example Response

```json
{
  "data": [
    {
      "id": "a3f5c9d2-1360-48a2-b389-abb346f85d04",
      "filename": "invoice-2024-01.pdf",
      "check_date": 1738368000,
      "status": "modified",
      "metadata_completeness_score": 85,
      "creator": "Microsoft Word for Microsoft 365",
      "producer": "Adobe PDF Library 15.0",
      "creator_truncated": false,
      "producer_truncated": false,
      "file_size": 524288,
      "page_count": 5,
      "pdf_version": "1.7",
      "creation_date": 1735689600,
      "modification_date": 1738281600,
      "has_javascript": false,
      "has_digital_signature": true,
      "has_embedded_files": false,
      "has_incremental_updates": true,
      "update_chain_length": 3,
      "object_count": 234,
      "usage_caution": {
        "safe_for_automated_adverse_decision": false,
        "recommended_action": "route_to_human_review",
        "message": "Structural evidence of post-creation modification was found. Route this document to a human reviewer before any decision — do not use this verdict as the sole basis for an automatic adverse decision against a person."
      }
    },
    {
      "id": "b7e2d8f1-2e1d-4c5f-9b8e-7a6d5c4b3a21",
      "filename": "contract.pdf",
      "check_date": 1738281600,
      "status": "intact",
      "metadata_completeness_score": 92,
      "creator": "Adobe Acrobat Pro DC",
      "producer": "Adobe PDF Library 15.0",
      "creator_truncated": false,
      "producer_truncated": false,
      "file_size": 1048576,
      "page_count": 12,
      "pdf_version": "1.7",
      "creation_date": 1735689600,
      "modification_date": 1735689600,
      "has_javascript": false,
      "has_digital_signature": true,
      "has_embedded_files": false,
      "has_incremental_updates": false,
      "update_chain_length": 1,
      "object_count": 567,
      "usage_caution": {
        "safe_for_automated_adverse_decision": false,
        "recommended_action": "no_action",
        "message": "No modification was detected. This is not a guarantee of authenticity — do not use this verdict as the sole basis for a consequential decision."
      }
    }
  ],
  "total": 1250,
  "limit": 100,
  "offset": 0,
  "has_more": true
}
```

---

## Error Responses

All errors follow this format:

```json
{
  "error": "Human-readable error message",
  "code": "machine_readable_error_code",
  "details": "Optional additional context (present for some errors)"
}
```

### 400 Bad Request

Invalid query parameters.

```json
{
  "error": "Invalid query parameters",
  "code": "invalid_request",
  "details": "limit must be between 1 and 500"
}
```

**Causes:**

- `limit` is less than 1 or greater than 500
- `offset` is negative
- `from_date` or `to_date` not valid Unix timestamps
- `status` is not one of `intact`, `modified`, `inconclusive`
- `from_date` is later than `to_date`

**Solution:** Check your query parameters against the documented ranges.

**Examples of Invalid Requests:**

```bash
# Wrong - limit too high
curl 'https://api.htpbe.tech/v1/checks?limit=1000'

# Wrong - invalid status value
curl 'https://api.htpbe.tech/v1/checks?status=yes'
```

---

### 401 Unauthorized

Authentication errors (same as other endpoints).

**See:** [analyze.md](./analyze.md#401-unauthorized) for details.

---

### 403 Forbidden

Returned when the API key exists but has been deactivated.

```json
{
  "error": "This API key has been deactivated. Please contact support.",
  "code": "inactive_client"
}
```

**Note:** `inactive_client` is the only 403 a read endpoint returns. The `test_url_required` and `account_restricted` cases are raised only by `POST /analyze`.

---

### 500 Internal Server Error

Server error during query execution.

```json
{
  "error": "Failed to fetch checks",
  "code": "internal_error",
  "request_id": "3f2a9c1e-5b7d-4e8a-9c0f-1d2e3b4a5c6d"
}
```

`request_id` is the id of this request, also returned in the `x-request-id` header.

**Cause:** Unexpected database or server error.

**Solution:**

- Retry the request
- Simplify filters (remove some parameters)
- If persists, contact support with the `request_id`

---

## Use Cases

### 1. Export All Your Data

Download all your check results for backup or external analysis:

```javascript
async function exportAllChecks() {
  let allChecks = [];
  let offset = 0;
  const limit = 500;

  while (true) {
    const response = await fetch(
      `https://api.htpbe.tech/v1/checks?limit=${limit}&offset=${offset}`,
      {
        headers: { Authorization: `Bearer ${process.env.HTPBE_API_KEY}` },
      }
    );

    const page = await response.json();
    allChecks.push(...page.data);

    if (!page.has_more) break;
    offset += limit;

    // Progress indicator
    console.log(`Downloaded ${allChecks.length} / ${page.total} checks`);
  }

  // Save to file
  const fs = require('fs');
  fs.writeFileSync('my-checks-backup.json', JSON.stringify(allChecks, null, 2));

  console.log(`✅ Exported ${allChecks.length} checks`);
}
```

---

### 2. Calculate Custom Tool Statistics

Build your own tool analytics from raw data:

```javascript
async function calculateToolStats(toolName) {
  // Get all checks for this tool
  let allChecks = [];
  let offset = 0;

  while (true) {
    const response = await fetch(
      `https://api.htpbe.tech/v1/checks?tool=${encodeURIComponent(toolName)}&limit=500&offset=${offset}`,
      { headers: { Authorization: `Bearer ${apiKey}` } }
    );

    const page = await response.json();
    allChecks.push(...page.data);
    if (!page.has_more) break;
    offset += 500;
  }

  // Separate by role
  const asCreator = allChecks.filter((c) => c.creator === toolName);
  const asProducer = allChecks.filter((c) => c.producer === toolName);

  // Calculate statistics
  return {
    tool: toolName,
    totalUsage: allChecks.length,

    // As Creator
    totalUsageAsCreator: asCreator.length,
    modifiedAsCreator: asCreator.filter((c) => c.status === 'modified').length,
    modificationRateAsCreator:
      asCreator.length > 0
        ? Math.round(
            (asCreator.filter((c) => c.status === 'modified').length / asCreator.length) * 100
          )
        : 0,
    avgFileSizeAsCreator:
      asCreator.length > 0
        ? Math.round(asCreator.reduce((sum, c) => sum + c.file_size, 0) / asCreator.length)
        : 0,

    // As Producer
    totalUsageAsProducer: asProducer.length,
    modifiedAsProducer: asProducer.filter((c) => c.status === 'modified').length,
    modificationRateAsProducer:
      asProducer.length > 0
        ? Math.round(
            (asProducer.filter((c) => c.status === 'modified').length / asProducer.length) * 100
          )
        : 0,

    // Security features
    jsFilesAsProducer: asProducer.filter((c) => c.has_javascript).length,
    signedFilesAsProducer: asProducer.filter((c) => c.has_digital_signature).length,
  };
}

const stats = await calculateToolStats('Adobe PDF Library 15.0');
console.log(stats);
```

---

### 3. Discover All Unique Tools

Find all PDF tools used across your checks:

```javascript
async function discoverAllTools() {
  let allChecks = [];
  let offset = 0;

  // Download all checks
  while (true) {
    const response = await fetch(`https://api.htpbe.tech/v1/checks?limit=500&offset=${offset}`, {
      headers: { Authorization: `Bearer ${apiKey}` },
    });

    const page = await response.json();
    allChecks.push(...page.data);
    if (!page.has_more) break;
    offset += 500;
  }

  // Extract unique tools
  const creators = new Set(allChecks.map((c) => c.creator).filter(Boolean));
  const producers = new Set(allChecks.map((c) => c.producer).filter(Boolean));

  // Count occurrences
  const creatorCounts = {};
  const producerCounts = {};

  allChecks.forEach((check) => {
    if (check.creator) {
      creatorCounts[check.creator] = (creatorCounts[check.creator] || 0) + 1;
    }
    if (check.producer) {
      producerCounts[check.producer] = (producerCounts[check.producer] || 0) + 1;
    }
  });

  // Sort by count
  const topCreators = Object.entries(creatorCounts)
    .sort(([, a], [, b]) => b - a)
    .slice(0, 20);

  const topProducers = Object.entries(producerCounts)
    .sort(([, a], [, b]) => b - a)
    .slice(0, 20);

  console.log('\n=== Top 20 Creators ===');
  topCreators.forEach(([tool, count]) => {
    console.log(`${count.toString().padStart(5)} - ${tool}`);
  });

  console.log('\n=== Top 20 Producers ===');
  topProducers.forEach(([tool, count]) => {
    console.log(`${count.toString().padStart(5)} - ${tool}`);
  });

  return {
    uniqueCreators: creators.size,
    uniqueProducers: producers.size,
    topCreators,
    topProducers,
  };
}
```

---

### 4. Build Custom Analytics Dashboard

Create time-series charts and custom metrics:

```python
import requests
import pandas as pd
from datetime import datetime, timedelta
import os

api_key = os.getenv('HTPBE_API_KEY')

def fetch_all_checks():
    """Fetch all checks and convert to pandas DataFrame"""
    all_checks = []
    offset = 0
    limit = 500

    while True:
        response = requests.get(
            'https://api.htpbe.tech/v1/checks',
            params={'limit': limit, 'offset': offset},
            headers={'Authorization': f'Bearer {api_key}'}
        )

        data = response.json()
        all_checks.extend(data['data'])

        if not data['has_more']:
            break

        offset += limit

    return pd.DataFrame(all_checks)

# Load data
df = fetch_all_checks()

# Convert timestamps to dates
df['check_date_dt'] = pd.to_datetime(df['check_date'], unit='s')
df['creation_date_dt'] = pd.to_datetime(df['creation_date'], unit='s')

# Weekly modification trend
weekly_stats = df.groupby(pd.Grouper(key='check_date_dt', freq='W')).agg({
    'id': 'count',
    'status': lambda x: (x == 'modified').sum()
}).rename(columns={'id': 'total_checks', 'status': 'modified_count'})

weekly_stats['modification_rate'] = (
    weekly_stats['modified_count'] / weekly_stats['total_checks'] * 100
).round(1)

print("\n=== Weekly Modification Trend ===")
print(weekly_stats)

# Top 10 tools by modification rate
tool_analysis = df.groupby('producer').agg({
    'id': 'count',
    'status': lambda x: (x == 'modified').sum()
}).rename(columns={'id': 'count', 'status': 'is_modified'})

tool_analysis['mod_rate'] = (
    tool_analysis['is_modified'] / tool_analysis['count'] * 100
).round(1)

tool_analysis = tool_analysis[tool_analysis['count'] >= 10]  # Min 10 samples
tool_analysis = tool_analysis.sort_values('mod_rate', ascending=False)

print("\n=== Top 10 Tools by Modification Rate (min 10 samples) ===")
print(tool_analysis.head(10))
```

---

### 5. Security Alert System

Monitor for high-risk patterns and send alerts:

```javascript
async function securityMonitoring() {
  const response = await fetch('https://api.htpbe.tech/v1/checks?status=modified&limit=500', {
    headers: { Authorization: `Bearer ${process.env.HTPBE_API_KEY}` },
  });

  const page = await response.json();
  const modifiedChecks = page.data;

  // Critical patterns to alert on
  const alerts = [];

  // Alert 1: Signed documents that were modified
  const signedButModified = modifiedChecks.filter(
    (c) => c.has_digital_signature && c.status === 'modified'
  );
  if (signedButModified.length > 0) {
    alerts.push({
      severity: 'CRITICAL',
      type: 'Signed documents modified',
      count: signedButModified.length,
      samples: signedButModified.slice(0, 5).map((c) => ({
        id: c.id,
        filename: c.filename,
      })),
    });
  }

  // Alert 2: PDFs with JavaScript that were modified
  const maliciousJS = modifiedChecks.filter((c) => c.has_javascript);
  if (maliciousJS.length > 0) {
    alerts.push({
      severity: 'HIGH',
      type: 'Modified PDFs with JavaScript',
      count: maliciousJS.length,
      samples: maliciousJS.slice(0, 5).map((c) => ({
        id: c.id,
        filename: c.filename,
      })),
    });
  }

  // Send alerts (example: console, but could be email/Slack/etc.)
  if (alerts.length > 0) {
    console.log('\n⚠️  SECURITY ALERTS ⚠️\n');
    alerts.forEach((alert) => {
      console.log(`[${alert.severity}] ${alert.type}: ${alert.count} documents`);
      console.log('Samples:', JSON.stringify(alert.samples, null, 2));
      console.log('---\n');
    });

    // TODO: Send to monitoring system
    // await sendToSlack(alerts);
    // await sendEmail(alerts);
  } else {
    console.log('✅ No critical security issues detected');
  }

  return alerts;
}

// Run every hour
setInterval(securityMonitoring, 60 * 60 * 1000);
```

---

## Notes

### Performance

- **Response Time:** 100-800ms depending on result count and filters
- **Optimization:** Use specific filters to reduce query time
- **Pagination:** Smaller `limit` values (100-200) are faster than maximum (500)
- **Indexes:** Database is indexed on `check_date` and `api_key_id` for fast lookups

### Best Practices

**For Large Datasets:**

1. Use filters to reduce result set size
2. Paginate with `limit=500` for bulk exports
3. Consider implementing client-side caching

**For Real-Time Dashboards:**

1. Use smaller `limit` values (50-100)
2. Filter by recent dates (`from_date`)
3. Poll periodically (don't hammer the API)

**For Analytics:**

1. Export all data once, analyze locally
2. Use pandas/Excel for complex calculations
3. Re-export daily/weekly for fresh data

### Data Freshness

- **Real-Time:** No caching, results reflect latest check data
- **Updates:** New checks appear immediately in results
- **Ordering:** Results ordered by `check_date` descending (newest first)

### Limitations

- **Maximum `limit`:** 500 results per request
- **No custom sorting:** Results always sorted by `check_date DESC`
- **Filter combinations:** All filters use AND logic (not OR)
- **Tool filters:** Case-sensitive exact matches only

### Alternative Approaches

**If you need a single check:**

- Use `GET /api/v1/result/{id}` for full details of one check — pass the `id` field from any check in this response
- Only use `/checks` when you need multiple checks

---

**Related Endpoints:**

- [POST /api/v1/analyze](./analyze.md) - Analyze a PDF
- [GET /api/v1/result/{id}](./result.md) - Get full details of a single check
