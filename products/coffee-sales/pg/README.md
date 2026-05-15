---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Postgres — Продажи кофеен

## Роль в продукте

Двойная:

1. **Кэш-слой** между Java API и Greenplum — таблицы в схеме `cache.*`
   с TTL, держат агрегаты популярных запросов.
2. **Operational store** для real-time данных — таблицы в схеме `ops.*`,
   в первую очередь статус касс и активные открытые заказы.

Решение использовать Postgres как кэш — см.
[../decisions/0003-pg-as-cache-layer.md](../decisions/0003-pg-as-cache-layer.md).

## Содержимое

- **`cache.revenue_summary`** — кэш агрегатов выручки, TTL 5 минут
- **`cache.top_skus`** — кэш топа SKU, TTL 5 минут
- **`ops.cash_register`** — текущий статус касс, обновляется webhook'ом от POS
- **`ops.open_orders`** — текущие открытые заказы (для статусной плашки в UI)

## Кто пишет / читает

- **Пишет в `cache.*`**: Java API ([../java/](../java/))
- **Пишет в `ops.*`**: webhook от POS-системы (через тот же Java API,
  отдельный эндпойнт `/api/v1/sales/_internal/pos-webhook`)
- **Читает**: Java API
- **Внешние потребители**: нет

## Подробнее

- [model.md](model.md) — таблицы, индексы, TTL-политика
