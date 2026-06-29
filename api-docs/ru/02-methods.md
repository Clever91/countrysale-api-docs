# Country Sales API V2 — Методы

[← К содержанию](README.md)

---

Все методы ниже требуют аутентификации (`auth.userId` + `auth.token`). См.
[Аутентификацию](01-general.md#2-аутентификация) о получении токена и
[Выбор филиала](01-general.md#5-выбор-филиала) о блоке `filial`.

---

## 1. `getFilials` — список филиалов

**Описание:** Возвращает все активные филиалы страновой инсталляции. Используйте его, чтобы
узнать идентификаторы (`filial_id`, `filial_code`, `prefix`, `domain`), принимаемые
остальными методами. Блок `filial` не нужен, результат не пагинируется.

**Запрос:**
```json
{
    "method": "getFilials",
    "auth": { "userId": "d0_67", "token": "eyJhbGc..." }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "filials": [
            {
                "name": "Ташкентский филиал",
                "domain": "tashkent.salesdoc.io",
                "prefix": "f7",
                "filial_id": 7,
                "filial_code": 1001
            }
        ]
    }
}
```

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `name` | string | Название филиала |
| `domain` | string | Домен филиала |
| `prefix` | string | Табличный префикс (например `f7`) |
| `filial_id` | int | Внутренний id филиала |
| `filial_code` | int | Код 1С (`XML_ID`) |

---

## 2. `getAgent` — агенты

**Описание:** Возвращает торговых агентов выбранного(ых) филиала(ов), каждого вместе со
связанной учётной записью (пользователь с ролью «агент»), если она есть.

**Запрос:**
```json
{
    "method": "getAgent",
    "auth": { "userId": "d0_67", "token": "eyJhbGc..." },
    "filial": { "all": true },
    "params": { "limit": 100, "page": 1 }
}
```

**Ответ:**
```json
{
    "status": true,
    "result": {
        "agent": [
            {
                "CS_id": "f7-1001",
                "SD_id": "1001",
                "code_1C": "1001",
                "name": "Каримов Азиз",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` | string | Составной id `<префикс>-<SD_id>` |
| `SD_id` | string | Серверный id агента |
| `code_1C` | string \| null | Код 1С агента (`XML_ID`) |
| `name` | string | ФИО агента |
| `active` | string | `Y` / `N` |
| `user` | object \| null | Связанная учётная запись (роль = агент) или `null` |
| `user.login` | string | Логин связанного пользователя |
| `filial` | object | Филиал-источник (`filial_code`, `prefix`) |

**Параметры:** `params.limit` (1–5000, по умолчанию 100), `params.page` (по умолчанию 1).
Требуется [выбор филиала](01-general.md#5-выбор-филиала).

**Ошибки:** `422` если филиал не определён; `500` при SQL-ошибке (`debug.filial` указывает филиал).

---

## 3. `getClient` — клиенты

**Описание:** Возвращает полную карточку клиентов выбранного(ых) филиала(ов): геолокация,
признаки кредита/консигнации, банковские реквизиты, ссылки на категорию/город и агентов,
обслуживающих клиента (с днями маршрута по неделе).

**Запрос:**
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

**Ответ:**
```json
{
    "status": true,
    "result": {
        "client": [
            {
                "CS_id": "f7-2001",
                "SD_id": "2001",
                "code_1C": "2001",
                "name": "Магазин Салом",
                "firmName": "Salom Savdo MChJ",
                "address": "Ташкент, Чиланзар 12",
                "waymark": "Напротив школы",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `CS_id` / `SD_id` / `code_1C` | string \| null | Идентификаторы клиента |
| `name` | string | Название клиента (точки) |
| `firmName` | string | Название юр. лица |
| `address` | string | Адрес |
| `waymark` | string | Ориентир |
| `tel` | string | Телефон |
| `lon`, `lat` | float \| null | Долгота / широта |
| `allowKredit` | int | Разрешён кредит (`1` / `0`) |
| `allowConsig` | int | Разрешена консигнация (`1` / `0`) |
| `comment` | string | Примечания |
| `photo` | string \| null | Имя файла фото |
| `active` | string | `Y` / `N` |
| `inn` | string | ИНН |
| `bankDetails` | object | `bank`, `account`, `mfo` |
| `category` | object | Категория клиента (тройка id) |
| `city` | object | Город (тройка id) |
| `expeditor` | object | Экспедитор (тройка id; может быть `null`) |
| `agents` | array | Обслуживающие агенты: `id`, `code`, `days` (1=Пн … 7=Вс) |
| `filial` | object | Филиал-источник (`filial_code`, `prefix`) |

**Параметры:** `params.limit` (1–5000, по умолчанию 100), `params.page` (по умолчанию 1),
необязательный `params.period` (`from` + `to` по дате создания клиента — см.
[Фильтрация и период](01-general.md#7-фильтрация-и-период)).
Требуется [выбор филиала](01-general.md#5-выбор-филиала).

**Ошибки:** `422` если филиал не определён; `500` при SQL-ошибке.

---

## 4. `getVisit` — визиты

**Описание:** Возвращает записи о визитах агентов (роль = агент) выбранного(ых) филиала(ов),
**объединённые по всем филиалам** и отсортированные по дате, затем по id визита, с причинами
отказа, признаками фотоотчёта и GPS и суммой заказа за день для данного агента/клиента.
Пагинация считает полный набор по всем филиалам до нарезки.

**Запрос:**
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

**Ответ:**
```json
{
    "status": true,
    "result": {
        "visit": [
            {
                "agent_id": "55",
                "agent_name": "Каримов Азиз",
                "client_id": "2001",
                "client_name": "Магазин Салом",
                "category_name": "Класс A",
                "date": "2026-06-15",
                "start_date": "2026-06-15 09:30:00",
                "end_date": "2026-06-15 10:45:00",
                "planned": 1,
                "visited": 1,
                "reject": "Закрыто, Нет денег",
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

**Поля ответа:**

| Поле | Тип | Описание |
|------|-----|----------|
| `agent_id` | string | Id агента |
| `agent_name` | string | ФИО агента |
| `client_id` | string | Id клиента |
| `client_name` | string | Название клиента |
| `category_name` | string | Название категории клиента |
| `date` | string | Дата визита |
| `start_date` | string | Время прихода (check-in) |
| `end_date` | string | Время ухода (check-out) |
| `planned` | int | `1` если визит был запланирован |
| `visited` | int | `1` если визит состоялся |
| `reject` | string | Причины отказа через запятую (пусто, если нет) |
| `has_photo_report` | int | `1` если есть фотоотчёт |
| `gps_visit` | int | `1` если подтверждён по GPS |
| `has_order` | int | `1` если оформлен заказ |
| `order_summa` | float | Сумма заказа за этот день для данного агента/клиента |
| `filial` | object | Филиал-источник (`filial_code`, `prefix`) |

**Параметры:** `params.limit` (1–5000, по умолчанию 100), `params.page` (по умолчанию 1),
необязательный `params.filter.period.date` (`from` / `to`, включительно — см.
[Фильтрация и период](01-general.md#7-фильтрация-и-период)).
Требуется [выбор филиала](01-general.md#5-выбор-филиала).

**Ошибки:** `422` если филиал не определён; `500` при ошибке подсчёта или запроса.

---

[← К содержанию](README.md) | [← Основы](01-general.md)
