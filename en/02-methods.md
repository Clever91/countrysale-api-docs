# Country Sales API V2 — Methods

[← Back to contents](README.md)

---

All methods below require authentication (`auth.userId` + `auth.token`). See
[Authentication](01-general.md#2-authentication) for how to obtain a token, and
[Filial selection](01-general.md#5-filial-selection) for the `filial` block.

---

## 1. `getFilials` — list filials

**Description:** Returns every active filial (branch) of the country instance. Use it to
discover the identifiers (`filial_id`, `filial_code`, `prefix`, `domain`) accepted by the
other methods. No `filial` block is needed and the result is not paginated.

**Request:**
```json
{
    "method": "getFilials",
    "auth": { "userId": "d0_67", "token": "eyJhbGc..." }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "filials": [
            {
                "name": "Tashkent branch",
                "domain": "tashkent.salesdoc.io",
                "prefix": "f7",
                "filial_id": 7,
                "filial_code": 1001
            }
        ]
    }
}
```

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Filial name |
| `domain` | string | Filial domain |
| `prefix` | string | Table prefix (e.g. `f7`) |
| `filial_id` | int | Internal filial id |
| `filial_code` | int | 1C code (`XML_ID`) |

---

## 2. `getAgent` — agents

**Description:** Returns sales agents for the selected filial(s), each with its linked login
user (the user whose role is "agent"), if any.

**Request:**
```json
{
    "method": "getAgent",
    "auth": { "userId": "d0_67", "token": "eyJhbGc..." },
    "filial": { "all": true },
    "params": { "limit": 100, "page": 1 }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "agent": [
            {
                "CS_id": "f7-1001",
                "SD_id": "1001",
                "code_1C": "1001",
                "name": "Karimov Aziz",
                "active": "Y",
                "user": {
                    "CS_id": "f7-55",
                    "SD_id": "55",
                    "code_1C": "55",
                    "login": "akarimov"
                },
                "filial": { "filial_code": 1001, "prefix": "f7" }
            }
        ]
    },
    "pagination": { "limit": 100, "total": 45, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `CS_id` | string | Composite id `<prefix>-<SD_id>` |
| `SD_id` | string | Agent server-side id |
| `code_1C` | string \| null | Agent 1C code (`XML_ID`) |
| `name` | string | Agent full name |
| `active` | string | `Y` / `N` |
| `user` | object \| null | Linked login user (role = agent), or `null` |
| `user.login` | string | Login of the linked user |
| `filial` | object | Source filial (`filial_code`, `prefix`) |

**Parameters:** `params.limit` (1–5000, default 100), `params.page` (default 1).
Requires a [filial selection](01-general.md#5-filial-selection).

**Errors:** `422` if no filial resolves; `500` on SQL error (`debug.filial` names the branch).

---

## 3. `getClient` — clients

**Description:** Returns the full client card for clients in the selected filial(s), including
geolocation, credit/consignment flags, bank details, category/city references, and the agents
that service the client (with weekly routing days).

**Request:**
```json
{
    "method": "getClient",
    "auth": { "userId": "d0_67", "token": "eyJhbGc..." },
    "filial": { "prefix": "f7" },
    "params": {
        "limit": 50,
        "page": 1,
        "period": { "by": "create", "from": "2026-01-01", "to": "2026-06-30" }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "client": [
            {
                "CS_id": "f7-2001",
                "SD_id": "2001",
                "code_1C": "2001",
                "name": "Magazin Salom",
                "firmName": "Salom Savdo MChJ",
                "address": "Tashkent, Chilanzar 12",
                "waymark": "Opposite the school",
                "tel": "+998911234567",
                "lon": 69.2401,
                "lat": 41.2995,
                "allowKredit": 1,
                "allowConsig": 0,
                "comment": "",
                "photo": "client_2001.jpg",
                "active": "Y",
                "inn": "1234567890123",
                "bankDetails": { "bank": "Ipoteka Bank", "account": "20208000900...", "mfo": "00873" },
                "category": { "CS_id": "f7-3", "SD_id": "3", "code_1C": null },
                "city": { "CS_id": "f7-12", "SD_id": "12", "code_1C": null },
                "expeditor": { "CS_id": null, "SD_id": null, "code_1C": null },
                "agents": [
                    { "id": "d0_55", "code": null, "days": [1, 3, 5] }
                ],
                "filial": { "filial_code": 1001, "prefix": "f7" }
            }
        ]
    },
    "pagination": { "limit": 50, "total": 2340, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `CS_id` / `SD_id` / `code_1C` | string \| null | Client identifiers |
| `name` | string | Client (outlet) name |
| `firmName` | string | Legal entity name |
| `address` | string | Address |
| `waymark` | string | Landmark / directions |
| `tel` | string | Phone |
| `lon`, `lat` | float \| null | Longitude / latitude |
| `allowKredit` | int | Credit allowed (`1` / `0`) |
| `allowConsig` | int | Consignment allowed (`1` / `0`) |
| `comment` | string | Notes |
| `photo` | string \| null | Photo filename |
| `active` | string | `Y` / `N` |
| `inn` | string | Taxpayer id (`INN`) |
| `bankDetails` | object | `bank`, `account`, `mfo` |
| `category` | object | Client category (id trio) |
| `city` | object | City (id trio) |
| `expeditor` | object | Expeditor (id trio; may be all `null`) |
| `agents` | array | Servicing agents: `id`, `code`, `days` (1=Mon … 7=Sun) |
| `filial` | object | Source filial (`filial_code`, `prefix`) |

**Parameters:** `params.limit` (1–5000, default 100), `params.page` (default 1), optional
`params.period` (`from` + `to` filter on client creation date — see
[Filtering and period](01-general.md#7-filtering-and-period)).
Requires a [filial selection](01-general.md#5-filial-selection).

**Errors:** `422` if no filial resolves; `500` on SQL error.

---

## 4. `getVisit` — visits

**Description:** Returns agent visit records (role = agent) for the selected filial(s),
**merged across filials** and sorted by date then visit id, with reject reasons, photo-report
and GPS flags, and the day's order total for that agent/client. Pagination counts the full
result set across all filials before slicing.

**Request:**
```json
{
    "method": "getVisit",
    "auth": { "userId": "d0_67", "token": "eyJhbGc..." },
    "filial": { "all": true },
    "params": {
        "limit": 100,
        "page": 1,
        "filter": { "period": { "date": { "from": "2026-06-01", "to": "2026-06-30" } } }
    }
}
```

**Response:**
```json
{
    "status": true,
    "result": {
        "visit": [
            {
                "agent_id": "55",
                "agent_name": "Karimov Aziz",
                "client_id": "2001",
                "client_name": "Magazin Salom",
                "category_name": "A-class",
                "date": "2026-06-15",
                "start_date": "2026-06-15 09:30:00",
                "end_date": "2026-06-15 10:45:00",
                "planned": 1,
                "visited": 1,
                "reject": "Closed, No money",
                "has_photo_report": 1,
                "gps_visit": 1,
                "has_order": 1,
                "order_summa": 125000.50,
                "filial": { "filial_code": 1001, "prefix": "f7" }
            }
        ]
    },
    "pagination": { "limit": 100, "total": 4567, "page": 1 }
}
```

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `agent_id` | string | Agent id |
| `agent_name` | string | Agent full name |
| `client_id` | string | Client id |
| `client_name` | string | Client name |
| `category_name` | string | Client category name |
| `date` | string | Visit date |
| `start_date` | string | Check-in time |
| `end_date` | string | Check-out time |
| `planned` | int | `1` if the visit was planned |
| `visited` | int | `1` if the visit took place |
| `reject` | string | Comma-separated reject reasons (empty if none) |
| `has_photo_report` | int | `1` if a photo report exists |
| `gps_visit` | int | `1` if confirmed by GPS |
| `has_order` | int | `1` if an order was placed |
| `order_summa` | float | Total order amount for that agent/client on that day |
| `filial` | object | Source filial (`filial_code`, `prefix`) |

**Parameters:** `params.limit` (1–5000, default 100), `params.page` (default 1), optional
`params.filter.period.date` (`from` / `to`, inclusive — see
[Filtering and period](01-general.md#7-filtering-and-period)).
Requires a [filial selection](01-general.md#5-filial-selection).

**Errors:** `422` if no filial resolves; `500` on a count or query error.

---

[← Back to contents](README.md) | [← Basics](01-general.md)
