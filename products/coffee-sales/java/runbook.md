---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Runbook — Java API / Продажи кофеен

## API отвечает 5xx

**Симптом**: алерт `coffee-sales-api 5xx rate > 1%` в Slack.

**Действия**:

1. Проверить логи в Kibana: `service:coffee-sales-api AND level:ERROR`.
2. Типичные причины:
   - **GP недоступен** → проверить статус GP, см. [../gp/runbook.md](../gp/runbook.md)
   - **PG переполнен (cache table)** → запустить `coffee-cache-cleanup`
     вручную, см. [../dpfw/](../dpfw/)
   - **JWT/auth gateway лежит** → эскалировать в команду gateway
3. Если виноват наш код после деплоя — откат через CI.

## API тормозит (latency > 1 сек на p95)

**Симптом**: алерт `coffee-sales-api p95 > 1s`.

**Действия**:

1. Проверить cache hit rate:
   ```sql
   SELECT COUNT(*) FILTER (WHERE expires_at > NOW()) AS hits,
          COUNT(*) AS total
   FROM cache.revenue_summary;
   ```
   Норма: hit rate >70%. Ниже — кэш не работает, все запросы
   льются в GP.
2. Если кэш пустой:
   - Был ли недавно `coffee-cache-cleanup` слишком агрессивный? (баг)
   - Был ли недавно деплой API, поменявший формат `cache_key`?
     Старые ключи стали невалидны.
3. Если кэш ок, тормозит сам GP — см. [../gp/runbook.md](../gp/runbook.md).

## POS-webhook не доходит

**Симптом**: статус касс в дэшборде застрял (старый `last_seen_ts`).

**Действия**:

1. Проверить логи API на эндпойнт `/_internal/pos-webhook`:
   ```
   service:coffee-sales-api AND path:"/v1/sales/_internal/pos-webhook"
   ```
2. Если запросов нет — POS не шлёт. Эскалировать в POS-команду.
3. Если запросы идут, но 4xx/5xx — наша ошибка. Логи покажут детали:
   - `401` — ротировался JWT POS-сервиса
   - `400` — POS поменял формат payload (breaking change без согласования)
   - `500` — БД недоступна

## После рестарта реплики кэш холодный

**Симптом**: после деплоя пользователи жалуются на тормоза первые 5 минут.

**Действия**: ничего, ожидаемо. Cache в Postgres — общий между репликами,
но при rolling deploy кэш может быть пустой если совпали с
`coffee-cache-cleanup`. Через 5 минут заполнится.

Если нужен warmup — добавить ADR на pre-warm после деплоя
(не реализовано, не приоритет).

## On-call

@sales-data-team. Эскалация по auth — @platform-gateway. Эскалация по
БД — @gp-dba.
