---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Модель данных — Greenplum / Продажи кофеен

## Схема

```mermaid
erDiagram
  fact_check ||--o{ fact_check_item : "1:N"
  fact_check }o--|| dim_location : "location_id"
  fact_check }o--|| dim_employee : "employee_id"
  fact_check_item }o--|| dim_sku : "sku_id"

  fact_check {
    bigint check_id PK
    timestamptz check_ts
    bigint location_id FK
    bigint employee_id FK
    numeric total
    int items_count
    text payment_method
  }
  fact_check_item {
    bigint check_item_id PK
    bigint check_id FK
    bigint sku_id FK
    int qty
    numeric price
  }
  dim_location {
    bigint location_id PK
    text name
    text city
    text region
    text timezone
  }
  dim_sku {
    bigint sku_id PK
    text name
    text category
    numeric base_price
  }
  dim_employee {
    bigint employee_id PK
    text name
    text role
  }
```

## fact_check

- **Партиционирование**: `RANGE` по `check_ts`, по дням, retention 3 года.
  Старшие партиции переезжают в external table на S3.
- **Распределение**: `DISTRIBUTED BY (location_id)` — большинство запросов
  фильтруются по точке, redistribute не нужен для джойна с `dim_location`.
- **Индексы**: `(check_ts, location_id)` — основной для агрегатов.
- **DDL**: `git/coffee-ddl/fact_check.sql` (вымышленный путь для примера)

## fact_check_item

- **Партиционирование**: `RANGE` по `check_id` (по диапазонам), не по дате.
  Запросы на позиции почти всегда идут через `fact_check` с фильтром по
  дате, так что партиционируем по основному джойн-ключу.
- **Распределение**: `DISTRIBUTED BY (check_id)`.
- **Индексы**: `(sku_id)` для топ-SKU за период.

## dim_*

- **Распределение**: `DISTRIBUTED REPLICATED` (таблицы маленькие, реплицируем
  на все сегменты для быстрых джойнов).
- **SCD**: текущее состояние, без истории. Если потребуется история
  изменений (например, переименование точки) — нужен SCD type 2.
  Сейчас acceptable trade-off.

## mv_revenue_hourly

View, которое объединяет:

- `coffee._mv_revenue_hourly_snapshot` — ночной полный rebuild в 03:00
- `coffee._mv_revenue_hourly_incr` — incremental, обновляется ETL'ом каждые 15 минут

```sql
CREATE OR REPLACE VIEW coffee.mv_revenue_hourly AS
SELECT * FROM coffee._mv_revenue_hourly_snapshot
WHERE hour_bucket < (SELECT MIN(hour_bucket) FROM coffee._mv_revenue_hourly_incr)
UNION ALL
SELECT * FROM coffee._mv_revenue_hourly_incr;
```

Колонки:

- `hour_bucket` (`timestamptz`) — начало часового бакета (UTC)
- `location_id` (`bigint`)
- `revenue` (`numeric`) — сумма `total` чеков в бакете
- `check_count` (`int`)
- `avg_check` (`numeric`) — производное

**Решение, почему гибрид** — см. [../decisions/0002-materialized-view-refresh-strategy.md](../decisions/0002-materialized-view-refresh-strategy.md).

## Что НЕ в этой модели

- **Чаевые** — POS их собирает, в витрину не льём (политика финансового отдела).
- **Скидки/промокоды** — отдельный продукт (`marketing-loyalty`, не реализован
  в этом репо).
- **История изменений сделок (SCD type 2)** — храним только текущее состояние.
- **Real-time данные** — лаг до 15 минут, см. [../decisions/0001-near-real-time-via-cdc.md](../decisions/0001-near-real-time-via-cdc.md).
