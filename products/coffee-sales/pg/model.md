---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Модель данных — Postgres / Продажи кофеен

## Схемы

- `cache` — кэш агрегатов из Greenplum
- `ops` — operational state real-time данных от POS

## cache.revenue_summary

```sql
CREATE TABLE cache.revenue_summary (
  cache_key   text PRIMARY KEY,        -- хэш фильтров: location_id+from+to
  payload     jsonb NOT NULL,          -- сериализованный ответ API
  expires_at  timestamptz NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT NOW()
);
CREATE INDEX ON cache.revenue_summary (expires_at);
```

- **TTL**: 5 минут от `created_at`
- **Инвалидация**: только по TTL, не по событиям
- **Размер**: ~10 тыс. ключей в hot dataset, <500 МБ
- **Чистка**: cron job в DPFW каждый час удаляет `WHERE expires_at < NOW()`

## cache.top_skus

```sql
CREATE TABLE cache.top_skus (
  cache_key   text PRIMARY KEY,
  payload     jsonb NOT NULL,
  expires_at  timestamptz NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT NOW()
);
```

То же, что `revenue_summary`. Разделены для удобства мониторинга
(разные паттерны hit rate).

## ops.cash_register

```sql
CREATE TABLE ops.cash_register (
  register_id   bigint PRIMARY KEY,
  location_id   bigint NOT NULL,
  status        text NOT NULL,         -- 'open' | 'closed' | 'error'
  last_check_ts timestamptz,           -- когда был последний чек
  last_seen_ts  timestamptz NOT NULL,  -- heartbeat
  payload       jsonb                  -- доп. инфа от POS
);
CREATE INDEX ON ops.cash_register (location_id);
```

- **Источник**: webhook от POS, прямо в API (минуя ETL)
- **Лаг**: ~2 секунды от события на кассе до записи в Postgres
- **Чтение**: API эндпойнт `/api/v1/sales/registers/status`

## ops.open_orders

```sql
CREATE TABLE ops.open_orders (
  order_id      bigint PRIMARY KEY,
  location_id   bigint NOT NULL,
  opened_at     timestamptz NOT NULL,
  state         text NOT NULL,         -- 'pending' | 'in_progress' | 'ready'
  items         jsonb NOT NULL
);
CREATE INDEX ON ops.open_orders (location_id, opened_at);
```

- **Lifecycle**: создаётся webhook'ом при открытии заказа, удаляется при
  завершении (через webhook `order_completed`).
- **Страховка от утечки**: cron-job `coffee-cleanup-stale-orders` чистит
  записи старше 24 часов.

## Что НЕ в этой БД

- **Исторические данные** — всё в Greenplum.
- **Бизнес-логика** — никаких триггеров, всё в Java API.
- **Real-time чек-айтемы** — только агрегат `last_check_ts` в `cash_register`.
  Если потребуется детализация — рассмотреть CDC (см. [../decisions/0001-near-real-time-via-cdc.md](../decisions/0001-near-real-time-via-cdc.md)).
