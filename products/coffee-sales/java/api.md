---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# REST API — Продажи кофеен

База: `https://dash.berloga.internal/api/v1/sales`

Аутентификация: JWT в заголовке `Authorization: Bearer <token>`.
Лимит: 100 RPS на клиента (по `sub` из JWT).
Версионирование: URL-prefix `/v1`. Breaking changes → `/v2`.

## GET /revenue

Выручка за период.

**Параметры**:
| Параметр | Тип | Обязателен | Описание |
|---|---|---|---|
| `from` | `date` (ISO) | да | Начало периода (включительно) |
| `to` | `date` (ISO) | да | Конец периода (включительно) |
| `location_id` | `int` | нет | Фильтр по точке. Без него — суммарно по сети |
| `region` | `string` | нет | Фильтр по региону |

**Ответ**:
```json
{
  "period": { "from": "2026-05-08", "to": "2026-05-14" },
  "filters": { "location_id": 42 },
  "total_revenue": 1247500.00,
  "check_count": 8420,
  "avg_check": 148.16,
  "by_day": [
    { "date": "2026-05-08", "revenue": 175200.00, "checks": 1180 }
  ]
}
```

**Источник**: `coffee.mv_revenue_hourly` ([../gp/model.md](../gp/model.md))
**Кэш**: 5 минут в `pg.cache.revenue_summary` ([../pg/model.md](../pg/model.md))

## GET /revenue/hourly

Почасовая выручка точки за один день.

**Параметры**:
| Параметр | Тип | Обязателен | Описание |
|---|---|---|---|
| `date` | `date` | да | День (в часовом поясе точки) |
| `location_id` | `int` | да | Точка |

**Ответ**:
```json
{
  "date": "2026-05-15",
  "location_id": 42,
  "timezone": "Europe/Moscow",
  "hourly": [
    { "hour": 7, "revenue": 4200.00, "checks": 28 },
    { "hour": 8, "revenue": 12800.00, "checks": 84 }
  ]
}
```

**Источник**: `coffee.mv_revenue_hourly`

## GET /skus/top

Топ продаваемых SKU за период.

**Параметры**: `from`, `to`, `limit` (default 20, max 100), `location_id` (опц.)

**Ответ**:
```json
{
  "period": { "from": "2026-05-08", "to": "2026-05-14" },
  "items": [
    { "sku_id": 101, "name": "Капучино 330мл", "qty": 4820, "revenue": 1205000.00 }
  ]
}
```

## GET /locations

Список точек.

**Без параметров.** Возвращает все активные точки. Кэшируется агрессивно
(TTL 1 час), т.к. справочник меняется редко.

## GET /registers/status

Real-time статус касс.

**Параметры**: `location_id` (опц.)

**Ответ**:
```json
{
  "registers": [
    {
      "register_id": 4201,
      "location_id": 42,
      "status": "open",
      "last_check_ts": "2026-05-15T10:42:13Z",
      "last_seen_ts": "2026-05-15T10:43:55Z"
    }
  ]
}
```

**Источник**: `pg.ops.cash_register` (без кэша, real-time).

## POST /_internal/pos-webhook

Внутренний эндпойнт для приёма webhook'ов от POS. **Не для UI.**

**Auth**: отдельный JWT с `scope: pos-webhook` (выдаётся только сервисному
аккаунту POS-системы).

**Тело**: см. [../decisions/](../decisions/) (TODO: добавить ADR с контрактом).

## Версионирование и deprecation

- При breaking change — поднимаем major: `/v1` → `/v2`.
- Старая версия живёт минимум 6 месяцев параллельно с новой.
- Уведомление потребителей — за 90 дней до отключения через рассылку
  + баннер в дэшборде для frontend-команд.

## Лимиты

- 100 RPS на JWT
- Пагинация через `limit` + `offset` (max `limit` = 500)
- Максимальный `to - from` для `/revenue` — 90 дней
