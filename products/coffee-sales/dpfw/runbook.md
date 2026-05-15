---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Runbook — DPFW / Продажи кофеен

## coffee-sales-etl упал с третьим retry

**Симптом**: алерт `coffee-sales-etl failed (3 attempts)` в Slack.

**Действия**:

1. Открыть DPFW UI → job `coffee-sales-etl` → последний запуск → логи.
2. Типичные причины:
   - **POS API недоступен** (HTTP 5xx, timeout) → проверить статус
     POS-системы, эскалировать в команду POS. Лаг данных будет нарастать.
   - **GP закрыт на бэкап / DDL** → подождать, после окна job догонит сам.
   - **Conflict при INSERT в `_mv_revenue_hourly_incr`** → редко, обычно
     значит кривой код после деплоя. Откатить последний релиз
     `coffee-sales-etl`.
3. Запустить вручную через DPFW UI после устранения причины.

## coffee-mv-snapshot не отработал ночью

**Симптом**: утром аналитики жалуются на странные цифры за вчерашний
день, алерт `coffee_mv_snapshot_stale`.

**Действия**:

1. Проверить лог job `coffee-mv-snapshot`.
2. Если упал на `REFRESH MATERIALIZED VIEW` — см.
   [../gp/runbook.md → Не отрабатывает ночной refresh](../gp/runbook.md).
3. После починки запустить руками: в DPFW UI → `coffee-mv-snapshot` → "Run now".
4. Проверить, что в `coffee._mv_revenue_hourly_snapshot` появились
   данные за вчерашний день.

## Расхождение между Postgres ops и реальностью на кассе

**Симптом**: «на кассе видно открытый заказ, в дэшборде его нет», или наоборот.

**Действия**:

1. Это не job DPFW, а webhook от POS → Java API → Postgres. Эскалировать
   в Java-runbook ([../java/runbook.md](../java/runbook.md)).
2. Если в Java всё ок — копать в POS-команду.

## Один из source-dump'ов не пришёл (HR/Catalog)

**Симптом**: алерт `coffee-dim-snapshot failed: source missing`.

**Действия**:

1. Проверить S3-bucket `s3://corp-dumps/<source>/` — есть ли файл за сегодня?
2. Если нет — связаться с владельцем source-системы. Job `coffee-dim-snapshot`
   терпит сутки без обновления (последний snapshot всё ещё актуален).
3. Если 2+ дня без обновления — приостановить `coffee-mv-snapshot`
   (могут быть некорректные джойны), подключать дежурного.
