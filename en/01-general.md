# Country Sales API V2 — Basics

[← Back to contents](README.md)

---

## 1. API overview

### What is Country Sales API V2?

Country Sales API V2 is a programmatic, **read-only** interface for pulling operational data
out of a Country Sales (`cs3`) deployment. One deployment serves one country and reads from a
separate per-distributor (dealer) database; the API exposes that data **across all of the
country's filials (branches)** through a single endpoint. It lets you:

- **Authenticate** and obtain an access token (`login`)
- **List filials** (branches) of the country instance (`getFilials`)
- **Read sales agents** and their login users (`getAgent`)
- **Read clients** (full client card, including routing days and bank details) (`getClient`)
- **Read agent visits** with photo-report / GPS flags and order totals (`getVisit`)

> For write-back (creating orders, syncing references, warehouse and finance operations) use
> the **[SalesDoc API V2](https://github.com/Clever91/salesdoc-api-doc/blob/main/en/README.md)**.

### Core principles

| Principle | Description |
|-----------|-------------|
| **Single endpoint** | All requests go to one URL `/api/v2` |
| **Method in body** | Operation is selected by the `method` field in the JSON body |
| **POST only** | All requests use HTTP POST |
| **JSON format** | Request and response bodies are always JSON (UTF-8) |
| **Token authentication** | All requests except `login` require `userId` and `token` |
| **Multi-filial** | Most methods read from one or more filials chosen via the `filial` block |
| **Read only** | This API does not create or modify data |

### Basic concepts

- **CS_id** — composite identifier in Country Sales: `<filial-prefix>-<SD_id>` (e.g. `f7-123`)
- **SD_id** — server-side identifier without filial prefix
- **code_1C** — external identifier in the 1C system (`XML_ID`); may be `null`
- **Filial** — a country subdivision (branch) with its own prefixed set of tables

---

## 2. Authentication

The API uses stateless token authentication. Obtain a token via `login`, then send it in the
`auth` block of every other request.

### Method: `login`

**Description:** Authenticate a user and obtain an access token.

**Request:**
```json
{
    "method": "login",
    "auth": {
        "login": "sd_user",
        "password": "your_password"
    }
}
```

**Success response:**
```json
{
    "status": true,
    "result": {
        "userId": "d0_67",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6InNhbGVzZG9jLXYyIn0..."
    }
}
```

**Errors:**

| Code | Message | Description |
|------|---------|-------------|
| 400 | `login/password required.` | `login` or `password` missing |
| 401 | `Invalid credentials.` | User not found, or password does not match |
| 403 | `User disabled.` | The user exists but is inactive (`active = 0`) |

> **Password formats.** The server accepts bcrypt / argon2 hashes, legacy md5 and
> double‑md5 hashes, and (for very old tenants) plain values. If the primary hash does not
> match, a `dealer_password` fallback is also checked.

### The token

The token is a signed **JWT** (`HS256`, header `kid: salesdoc-v2`) whose payload carries the
user id, login, and an expiry. It is **valid for 30 days** from issue. Send it together with
the returned `userId` in every subsequent request:

```json
{
    "method": "getFilials",
    "auth": {
        "userId": "d0_67",
        "token": "eyJhbGc..."
    }
}
```

The server recomputes the signature and checks that the token has not expired and that its
`uid` matches the numeric part of `userId`.

**Auth errors (all non-`login` methods):**

| Code | Message | Description |
|------|---------|-------------|
| 401 | `Missing auth (userId/token).` | `auth.userId` or `auth.token` not provided |
| 401 | `Invalid token.` | Bad signature, expired token, or `userId` / token mismatch |

---

## 3. Request structure

All requests share the same envelope:

```json
{
    "method": "method_name",
    "auth": {
        "userId": "d0_67",
        "token": "your_token"
    },
    "filial": {
        "all": true
    },
    "params": {
        "limit": 100,
        "page": 1,
        "period": { "by": "create", "from": "2026-01-01", "to": "2026-06-30" },
        "filter": { "period": { "date": { "from": "2026-06-01", "to": "2026-06-30" } } }
    }
}
```

### Field description

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `method` | string | Yes | Name of the method to call |
| `auth` | object | Yes | Authentication data |
| `auth.userId` | string | Yes\* | User ID from `login` (\*not used by `login` itself) |
| `auth.token` | string | Yes\* | Access token from `login` |
| `auth.login` | string | login only | User login (only for the `login` method) |
| `auth.password` | string | login only | User password (only for the `login` method) |
| `filial` | object | depends | Which filial(s) to read — see [Filial selection](#5-filial-selection) |
| `params` | object | No | Request parameters |
| `params.limit` | int | No | Page size, `1`–`5000` (default `100`) |
| `params.page` | int | No | Page number (default `1`) |
| `params.period` | object | No | Creation-date range filter (`getClient`) |
| `params.filter.period.date` | object | No | Visit-date range filter (`getVisit`) |

---

## 4. Response structure

### Success (with pagination):
```json
{
    "status": true,
    "result": {
        "data_key": [ ... ]
    },
    "pagination": {
        "limit": 100,
        "total": 5432,
        "page": 1
    }
}
```

The `data_key` is method-specific (`filials`, `agent`, `client`, `visit`). The `pagination`
block is included only when the method paginates and has results.

### Error response:
```json
{
    "status": false,
    "error": {
        "code": 422,
        "message": "filial context is required on collector."
    },
    "debug": {
        "msg": "optional context",
        "filial": "f7"
    }
}
```

The `debug` block is optional and is present mainly for `500` errors (it carries the SQL
message and the filial prefix that failed).

### Pre-dispatch errors

If the body is missing the `method` field, or the method is unknown, the server responds
before doing any work:

| Code | Message | Cause |
|------|---------|-------|
| 400 | `Missing "method".` | No `method` field in the JSON body |
| 404 | `Unknown method: <name>` | `method` is not one of the supported methods |

---

## 5. Filial selection

Every method except `login` and `getFilials` reads from one or more **filials**. Pass a
`filial` block selecting them in **one** of the following ways (checked in this order):

| Key | Type | Example | Effect |
|-----|------|---------|--------|
| `all` | bool | `true` | All active filials |
| `filial_id` / `filialId` / `id` / `ids` | int or CSV string | `7` or `"7,9"` | By internal filial id |
| `filial_code` / `filialCode` / `code` / `codes` | int or CSV string | `1001` | By 1C code (`XML_ID`) |
| `prefix` | string | `"f7"` or `"7"` | By filial prefix (a leading `f` is added if missing) |
| `domain` | string | `"branch.salesdoc.io"` | By filial domain (case-insensitive) |
| *(none provided)* | — | — | Inferred from the request `Host` header |

If no filial can be resolved, methods that require one return:

| Code | Message |
|------|---------|
| 422 | `filial context is required on collector.` |

`getFilials` ignores this block and always returns every active filial. Use it first to
discover the `filial_id`, `filial_code`, `prefix`, and `domain` values you can pass to the
other methods.

---

## 6. Pagination

| Parameter | Type | Default | Description |
|-----------|------|:-------:|-------------|
| `limit` | int | 100 | Records per page. Clamped to the range `1`–`5000`. |
| `page` | int | 1 | Current page number (minimum `1`). |

**Offset formula:** `offset = (page - 1) * limit`

`getFilials` returns the full list and is not paginated. `getAgent`, `getClient`, and
`getVisit` return a `pagination` block with the effective `limit`, the total row count
(`total`), and the requested `page`. For `getVisit`, `total` is counted across **all**
selected filials before the page is sliced.

---

## 7. Filtering and period

Two methods accept an optional date range. Note that the two methods use **different shapes**
(this mirrors the underlying implementation).

### `getClient` — by client creation date

```json
"params": {
    "period": { "by": "create", "from": "2026-01-01", "to": "2026-06-30" }
}
```

| Field | Description |
|-------|-------------|
| `from` | Start date (`YYYY-MM-DD`; expanded to `00:00:00`) |
| `to` | End date (`YYYY-MM-DD`; expanded to `23:59:59`) |
| `by` | Reserved; clients are filtered by creation date (`CREATE_AT`) |

Both `from` and `to` must be present for the filter to apply.

### `getVisit` — by visit date

```json
"params": {
    "filter": { "period": { "date": { "from": "2026-06-01", "to": "2026-06-30" } } }
}
```

| Field | Description |
|-------|-------------|
| `from` | First visit date, inclusive (`YYYY-MM-DD`) |
| `to` | Last visit date, inclusive (`YYYY-MM-DD`) |

---

## 8. Object identifiers

Records are identified in three ways:

| ID | Description | Example |
|----|-------------|---------|
| `CS_id` | Composite Country Sales id: `<prefix>-<SD_id>` | `f7-123` |
| `SD_id` | Server-side id (no prefix) | `123` |
| `code_1C` | External 1C code (`XML_ID`); may be `null` | `000000001` |

Nested objects (`category`, `city`, `expeditor`, `user`) carry the same trio so they can be
matched against the corresponding reference. The `filial` block on each record reports the
filial it came from (`filial_code` = the filial's 1C code, `prefix` = its table prefix).

---

## 9. Error codes

| Code | Description |
|------|-------------|
| 400 | Bad request — missing `method`, or missing `login` / `password` |
| 401 | Authentication error — missing or invalid `userId` / `token`, or invalid credentials |
| 403 | User is disabled (`active = 0`) |
| 404 | Unknown method |
| 422 | Filial context is required but could not be resolved |
| 500 | Server/SQL error (see the `debug` block for the message and filial) |

---

[← Back to contents](README.md) | [Next: Methods →](02-methods.md)
