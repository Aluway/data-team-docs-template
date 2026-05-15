---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Доступы — Greenplum / Продажи кофеен

## Роли GP

| Роль | Что может | Кому выдаём |
|---|---|---|
| `coffee_writer` | INSERT/UPDATE на `coffee.*`, refresh MV | сервисный аккаунт ETL `coffee-sales-etl` |
| `coffee_reader` | SELECT на `coffee.*` | Java API (`coffee-sales-api`) |
| `coffee_analyst` | SELECT на `coffee.*` + `EXPLAIN` | аналитики, DS |
| `coffee_admin` | DDL на `coffee.*`, доступ к `_mv_*` напрямую | @sales-data-team, @gp-dba |

## Запрос доступа

Через корпоративный self-service портал → группа доступов «coffee-sales».
Аппрув автоматический для `coffee_analyst`, ручной для остальных.

## Принципы

- **Никаких личных пользователей с writer/admin ролями.** Только сервисные.
- **Аналитики работают через `coffee_analyst`** — read-only, без доступа к
  `_mv_*` напрямую (только через view `coffee.mv_revenue_hourly`).
- **Секреты сервисных аккаунтов** — в Vault, путь `secret/data/coffee-sales/gp/*`.
  В этом файле паролей нет.

## Аудит

- Все запросы `coffee_writer` и `coffee_admin` логируются в `pg_log` с retention 90 дней.
- Раз в квартал @sales-data-team пересматривает список людей с
  `coffee_admin` — кто-то ушёл, кто-то новый.
