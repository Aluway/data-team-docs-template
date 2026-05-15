---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
repo: git/coffee-sales-api
---

# Java — Продажи кофеен

## Роль в продукте

REST API между React UI и хранилищами (Greenplum + Postgres). Также
принимает webhook'и от POS-системы для real-time данных (статус касс,
открытые заказы).

## Стэк и зависимости

- Java 21, Quarkus 3.x
- Подключения:
  - Greenplum (read-only через `coffee_reader`)
  - Postgres (read/write через `coffee_api_user`)
- Auth: внутренний JWT через корпоративный gateway
- Метрики: Micrometer → Prometheus
- Логи: structured JSON → Elastic

## Build / Deploy

- `./mvnw clean package` — сборка JAR
- `./mvnw quarkus:dev` — локальный dev-режим
- Деплой: общий процесс, см. [../../../processes/deploy.md](../../../processes/deploy.md)
- Реплики: 4 в проде (нагрузка балансируется gateway'ем)

## Подробнее

- [api.md](api.md) — справочник эндпойнтов
- [runbook.md](runbook.md) — эксплуатация
