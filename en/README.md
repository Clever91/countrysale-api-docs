# Country Sales API V2 — Full documentation

**Russian:** [Full documentation](../ru/README.md)

> **Version:** 2.0
> **Base URL:** `https://{domain}/api/v2`
> **Data format:** JSON
> **HTTP method:** POST (for all requests)
> **Scope:** Read-only data access over a Country Sales (cs3) country instance, across all of its filials (branches).

---

## Related APIs

Country Sales API V2 is part of the **SalesDoc** integration API family. It shares the same
request/response envelope, token model, and `CS_id` / `SD_id` / `code_1C` identifier
convention as its sibling. If you are unsure which API to use, start at the hub.

| Document | What it is |
|----------|------------|
| **[SalesDoc API V2](https://github.com/Clever91/salesdoc-api-doc/blob/main/en/README.md)** | The full read/write integration surface (~80 GET/SET methods: references, orders, warehouse, finance, photos). |
| **[Country Sales API V2](README.md)** | *(this document)* A focused read API over a country instance: login, filials, agents, clients, visits. |
| **[API hub](https://github.com/Clever91/salesdoc-docs)** | A landing page that explains both APIs and when to use which. |

---

## Quick find (for integrators)

| Task | Method(s) |
|------|-----------|
| Log in / get a token | [login](01-general.md#2-authentication) |
| List branches (filials) | [getFilials](02-methods.md#1-getfilials--list-filials) |
| Read sales agents | [getAgent](02-methods.md#2-getagent--agents) |
| Read clients (customers) | [getClient](02-methods.md#3-getclient--clients) |
| Read agent visits (with order totals) | [getVisit](02-methods.md#4-getvisit--visits) |

---

## Contents

### Basics

1. [API overview](01-general.md#1-api-overview)
2. [Authentication](01-general.md#2-authentication)
3. [Request structure](01-general.md#3-request-structure)
4. [Response structure](01-general.md#4-response-structure)
5. [Filial selection](01-general.md#5-filial-selection)
6. [Pagination](01-general.md#6-pagination)
7. [Filtering and period](01-general.md#7-filtering-and-period)
8. [Object identifiers](01-general.md#8-object-identifiers)
9. [Error codes](01-general.md#9-error-codes)

**File:** [01-general.md](01-general.md)

---

### Methods (read)

| #   | Method | Description | Auth | Filial |
| --- | ------ | ----------- | :--: | :----: |
| 1 | [`getFilials`](02-methods.md#1-getfilials--list-filials) | List all active filials | ✅ | — |
| 2 | [`getAgent`](02-methods.md#2-getagent--agents) | Sales agents (and their login users) | ✅ | ✅ |
| 3 | [`getClient`](02-methods.md#3-getclient--clients) | Clients (full client card) | ✅ | ✅ |
| 4 | [`getVisit`](02-methods.md#4-getvisit--visits) | Agent visits, merged across filials, with order totals | ✅ | ✅ |

**File:** [02-methods.md](02-methods.md)

---

[Next: Basics →](01-general.md)
