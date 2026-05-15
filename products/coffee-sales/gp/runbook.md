---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Runbook — Greenplum / Продажи кофеен

## Тормозит API на запросах в GP

**Симптом**: задержка `/api/v1/sales/revenue` >2 сек, в логах Java
видны slow query (>1 сек) к GP.

**Действия**:

1. Проверить, не идут ли тяжёлые ad-hoc запросы аналитиков:
   ```sql
   SELECT pid, usename, state, query_start, query
   FROM pg_stat_activity
   WHERE state = 'active' AND query NOT LIKE '%pg_stat%'
   ORDER BY query_start;
   ```
2. Если виноват ad-hoc — связаться с автором, перенести в off-peak.
3. Если виноват наш API — проверить кэш в Postgres
   ([../pg/runbook.md](../pg/runbook.md)). Возможно, кэш не работает,
   все запросы льются в GP.

## Расхождение mv_revenue_hourly с фактом

**Симптом**: аналитик жалуется, что выручка в дэшборде не совпадает с
прямым `SELECT SUM(total) FROM coffee.fact_check WHERE ...`.

**Действия**:

1. Проверить таймстамп последнего incremental refresh:
   ```sql
   SELECT MAX(hour_bucket), NOW() - MAX(hour_bucket) AS lag
   FROM coffee._mv_revenue_hourly_incr;
   ```
   Если `lag > 30 минут` — incremental не обновлялся, виноват ETL.
   См. [../dpfw/runbook.md](../dpfw/runbook.md).
2. Проверить ночной snapshot:
   ```sql
   SELECT MAX(hour_bucket) FROM coffee._mv_revenue_hourly_snapshot;
   ```
   Должен быть «вчерашний день».
3. Если расхождение в текущем часе на величину последней пачки —
   это **ожидаемое** поведение, см.
   [../decisions/0002-materialized-view-refresh-strategy.md](../decisions/0002-materialized-view-refresh-strategy.md).
   Объяснить аналитику.

## Не отрабатывает ночной refresh mv_revenue_hourly

**Симптом**: алерт `coffee_mv_snapshot_stale` в Slack `#coffee-sales-oncall`.

**Действия**:

1. Проверить, идёт ли refresh:
   ```sql
   SELECT pid, query_start, query
   FROM pg_stat_activity
   WHERE query LIKE '%REFRESH MATERIALIZED VIEW%';
   ```
2. Если идёт — подождать, типичное время ~7 минут.
3. Если зависло (>30 минут) — отменить, разобрать причину:
   ```sql
   SELECT pg_cancel_backend(<pid>);
   ```
4. После отмены — запустить вручную:
   ```sql
   REFRESH MATERIALIZED VIEW coffee._mv_revenue_hourly_snapshot;
   ```
5. Если повторяется — заводить инцидент, эскалация в @data-platform-lead.

## Партиции переполнились (старые данные не уехали в external)

**Симптом**: `df` на дисках сегментов >85%, команда `gpcheck` ругается.

**Действия**:

1. Проверить, отрабатывает ли monthly job партиционирования:
   ```bash
   # job в DPFW: coffee-archive-old-partitions
   ```
2. Проверить статус job в DPFW UI. Если последний прогон месяц назад —
   виноват DPFW, см. [../dpfw/runbook.md](../dpfw/runbook.md).
3. Если job отрабатывает, но данных всё равно много — поднять retention
   как ADR (например, с 3 до 2 лет), обсудить с заказчиком.

## On-call

@sales-data-team. Эскалация на DBA — @gp-dba (по тяжёлым проблемам с GP).
