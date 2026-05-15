---
owner: @sales-data-team
status: active
last-reviewed: 2026-05-15
---

# Архитектура — Продажи кофеен

## Контекст

Кто пользуется продуктом и какие внешние системы кормят его данными.

```mermaid
C4Context
  Person(manager, "Управляющий точки", "Смотрит свою точку")
  Person(regional, "Региональный менеджер", "Смотрит группу точек")
  Person(finops, "Финансовый отдел", "Делает выгрузки")

  System(sales, "Продажи кофеен", "Дэшборд + API")

  System_Ext(pos, "POS-система", "Источник чеков")
  System_Ext(hr, "HR-система", "Источник справочника сотрудников")
  System_Ext(catalog, "Каталог товаров", "Источник SKU")

  Rel(manager, sales, "смотрит")
  Rel(regional, sales, "смотрит")
  Rel(finops, sales, "выгружает")

  Rel(pos, sales, "стримит чеки", "REST + webhook")
  Rel(hr, sales, "ежедневный snapshot", "S3 dump")
  Rel(catalog, sales, "ежедневный snapshot", "S3 dump")
```

## Контейнеры

```mermaid
C4Container
  Person(user, "Пользователь")

  System_Boundary(sales, "Продажи кофеен") {
    Container(web, "UI", "React 18", "Дэшборды по точкам, почасовые карты, топ SKU")
    Container(api, "REST API", "Java 21 / Quarkus", "Агрегаты для UI, выгрузки")
    ContainerDb(pg, "Кэш / operational", "Postgres 15", "Агрегаты, статус касс")
    Container(etl, "ETL", "DPFW 2.x", "POS → витрина, snapshot HR/каталога")
    ContainerDb(gp, "Витрина", "Greenplum 6.25", "coffee.fact_check, dim_*, mv_*")
  }

  System_Ext(pos, "POS-система")
  System_Ext(hr, "HR-система")
  System_Ext(catalog, "Каталог товаров")

  Rel(user, web, "HTTPS")
  Rel(web, api, "HTTPS, JSON")
  Rel(api, pg, "SQL")
  Rel(api, gp, "SQL (тяжёлые агрегаты)")
  Rel(etl, gp, "пишет факты и измерения")
  Rel(etl, pg, "обновляет статус касс")
  Rel(pos, etl, "webhook + pull каждые 15 мин")
  Rel(hr, etl, "ежедневно")
  Rel(catalog, etl, "ежедневно")
```

## Поток данных (типичный запрос «выручка точки за неделю»)

1. Пользователь открывает страницу точки в UI.
2. React шлёт `GET /api/v1/sales/revenue?location_id=42&from=2026-05-08&to=2026-05-14`.
3. Java API проверяет кэш в `pg.cache.revenue_summary`. Если ключ свежий
   (≤5 мин) — возвращает из кэша.
4. Если кэш промахивается — запрос идёт в `gp.coffee.mv_revenue_hourly`,
   агрегируется по дням, кладётся в кэш.
5. Ответ возвращается в UI.

## Ключевые ограничения

- **Лаг данных до 15 минут** — ETL `coffee-sales-etl` запускается каждые
  15 минут. На вебхуки от POS не полагаемся для дэшборда (только для
  статуса касс, см. ниже).
- **Статус касс — почти real-time** — webhook от POS пишет напрямую в
  `pg.ops.cash_register`, минуя ETL. Лаг ~2 секунды.
- **MV перестраивается ночью** — `coffee.mv_revenue_hourly` полный
  rebuild в 03:00, в течение дня — incremental refresh каждые 15 мин.
  См. [decisions/0002-materialized-view-refresh-strategy.md](decisions/0002-materialized-view-refresh-strategy.md).
- **Часовые пояса** — все timestamps в БД в UTC, конвертация в часовой
  пояс точки происходит в API. См. [glossary.md → Соглашения о времени](../../glossary.md).
