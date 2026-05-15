---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
repo: git/coffee-sales-etl
---

# DPFW — Продажи кофеен

## Роль в продукте

ETL-пайплайн, который перекладывает данные из источников в Greenplum
и Postgres. Главные задачи:

1. **`coffee-sales-etl`** — каждые 15 минут вытягивает новые чеки из
   POS-системы, кладёт в `coffee.fact_check` / `coffee.fact_check_item`,
   обновляет `coffee._mv_revenue_hourly_incr`.
2. **`coffee-mv-snapshot`** — ночью в 03:00 делает полный rebuild
   `coffee._mv_revenue_hourly_snapshot`.
3. **`coffee-dim-snapshot`** — ежедневно в 02:00 обновляет измерения
   `coffee.dim_*` из HR-системы и каталога.
4. **`coffee-archive-old-partitions`** — раз в месяц переезд старых
   партиций (>3 лет) из `coffee.fact_check` в external table на S3.
5. **`coffee-cleanup-stale-orders`** — раз в час чистит зависшие записи
   в `pg.ops.open_orders`.
6. **`coffee-cache-cleanup`** — раз в час чистит истёкший кэш в `pg.cache.*`.

## Кто пишет / читает

- **Источники**:
  - POS-система (REST + webhook) — чеки и статус касс
  - HR-система (S3 dump ежедневно) — справочник сотрудников
  - Каталог товаров (S3 dump ежедневно) — справочник SKU
- **Приёмники**: Greenplum (`coffee.*`), Postgres (`ops.*`, `cache.*`)

## Подробнее

- [schedule.md](schedule.md) — cron, дерево зависимостей, retry-политика
- [runbook.md](runbook.md) — что делать когда упало
