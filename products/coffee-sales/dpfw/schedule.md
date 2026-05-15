---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Расписание ETL — Продажи кофеен

## Дерево зависимостей

```mermaid
flowchart TD
  pos[POS REST API]
  hr[HR S3 dump]
  cat[Catalog S3 dump]

  pos -->|каждые 15 мин| etl[coffee-sales-etl]
  hr -->|02:00| dims[coffee-dim-snapshot]
  cat -->|02:00| dims

  etl --> incr[(coffee._mv_revenue_hourly_incr)]
  dims --> dim[(coffee.dim_*)]

  snapshot[coffee-mv-snapshot] -->|03:00, после dims+etl| snap[(coffee._mv_revenue_hourly_snapshot)]
  dims --> snapshot
  etl --> snapshot

  archive[coffee-archive-old-partitions] -->|1-е число месяца, 04:00| ext[(external table on S3)]
  cleanup[coffee-cleanup-stale-orders] -->|каждый час| pg_ops[(pg.ops.open_orders)]
  cache_cleanup[coffee-cache-cleanup] -->|каждый час| pg_cache[(pg.cache.*)]
```

## Расписание

| Job | Cron | Время выполнения (типично) | Зависимости |
|---|---|---|---|
| `coffee-sales-etl` | `*/15 * * * *` | 1–3 мин | POS API доступен |
| `coffee-dim-snapshot` | `0 2 * * *` | 5 мин | HR/Catalog dumps в S3 за сегодня |
| `coffee-mv-snapshot` | `0 3 * * *` | 6–8 мин | `coffee-dim-snapshot` завершился, последний `coffee-sales-etl` за сутки прошёл |
| `coffee-archive-old-partitions` | `0 4 1 * *` | 30–60 мин | нет |
| `coffee-cleanup-stale-orders` | `0 * * * *` | <1 мин | нет |
| `coffee-cache-cleanup` | `0 * * * *` | <1 мин | нет |

## Retry-политика

- **`coffee-sales-etl`**: 3 попытки с экспоненциальной задержкой
  (1 мин, 5 мин, 15 мин). На 3-м фейле — алерт в Slack `#coffee-sales-oncall`.
- **`coffee-dim-snapshot`**: 2 попытки с задержкой 30 мин. На 2-м фейле —
  алерт + ручной запуск.
- **`coffee-mv-snapshot`**: 1 попытка. На фейле — алерт, дежурный
  принимает решение (могут быть pending запросы аналитиков, отменять
  опасно).
- Остальные: 1 попытка, на фейле — алерт low-priority.

## Окна простоя

- **02:00–03:00** — окно бэкапа GP. ETL `coffee-sales-etl` в это время
  ставится на паузу (логика в самом DPFW), потом догоняет на следующих
  cron-тиках.
- **Регламентное обслуживание GP** — раз в квартал, по согласованию с
  @gp-dba. На время — ETL в паузе, пользователи видят stale data.
